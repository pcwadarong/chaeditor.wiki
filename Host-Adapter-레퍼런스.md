[English](../host-adapters-reference.md) | 한국어

이 문서는 `chaeditor`에서 사용하는 모든 adapter를 TypeScript 기준으로 정리한 레퍼런스입니다.
특정 adapter의 정확한 함수 시그니처, 파라미터 타입, 반환 형태가 필요할 때 참고합니다.

어떤 adapter를 먼저 연결해야 하는지에 대한 판단 기준은 Storybook의 `Introduction / Host Adapters` 또는 [Next.js 통합 가이드](./nextjs-integration.md)에서 확인할 수 있습니다.

---

## 두 가지 adapter 형태

패키지는 연결하는 surface에 따라 두 가지 adapter 타입을 제공합니다.

| Type | Used by |
| --- | --- |
| `MarkdownRendererHostAdapters` | `MarkdownRenderer`와 읽기 전용 surface |
| `MarkdownEditorHostAdapters` | `MarkdownEditor`, toolbar, embed modal |

`MarkdownEditorHostAdapters`는 `MarkdownRendererHostAdapters`를 확장하므로, renderer adapter는 editor에서도 그대로 사용할 수 있습니다.

```ts
// chaeditor/react or chaeditor/core

type MarkdownRendererHostAdapters = {
  fetchLinkPreviewMeta?: FetchLinkPreviewMeta;
  imageViewerLabels?: Partial<MarkdownImageViewerLabels>;
  renderImage?: HostImageRenderer;
  resolveAttachmentHref?: ResolveAttachmentHref;
};

type MarkdownEditorHostAdapters = MarkdownRendererHostAdapters & {
  uploadFile?: UploadEditorFile;
  uploadImage?: UploadEditorImage;
  uploadVideo?: UploadEditorVideo;
};
```

---

## 공통 타입

각 adapter의 시그니처를 읽기 전에, 아래 공통 타입을 먼저 확인하면 이해가 쉬워집니다.

```ts
type EditorContentType = 'article' | 'project' | 'resume';

type EditorImageUploadKind = 'content' | 'thumbnail';

type EditorAttachment = {
  contentType: string;
  fileName: string;
  fileSize: number;
  url: string;
};

type LinkEmbedData = {
  // 패키지 내부에서 사용하는 shape입니다.
  // API 레이어는 이 형태에 맞는 객체를 반환해야 합니다.
  // 필요하면 chaeditor/core를 통해 실제 구조를 확인할 수 있습니다.
};

type PreviewImageSource = string | { src: string };
```

---

## Adapter 시그니처

### `uploadImage`

이미지 파일을 업로드하고 최종 public URL을 반환합니다.

```ts
type UploadEditorImage = (payload: {
  contentType: EditorContentType;
  file: File;
  imageKind: EditorImageUploadKind;
}) => Promise<string>;
```

**`contentType`** — editor가 현재 어떤 문맥에서 동작하는지 나타냅니다 (`'article'`, `'project'`, `'resume'`). 저장소 버킷, CDN prefix, 접근 정책을 구분해야 하는 제품에서는 이 값을 활용할 수 있습니다.

**`imageKind`** — `'content'`는 markdown 본문 안에 삽입되는 이미지, `'thumbnail'`은 커버나 미리보기 이미지를 의미합니다. CDN 정책이나 후처리 파이프라인이 다르면 이 값을 기준으로 분기할 수 있습니다.

**생략하면:** 이미지 업로드 UI는 렌더링될 수 있지만, 파일 기반 이미지 삽입은 host 구현 없이는 완료되지 않습니다.

---

### `uploadFile`

첨부 파일을 업로드하고, editor가 markdown에 삽입할 첨부 메타데이터를 반환합니다.

```ts
type UploadEditorFile = (payload: {
  contentType: EditorContentType;
  file: File;
}) => Promise<EditorAttachment>;
```

**반환 형태:**

```ts
type EditorAttachment = {
  contentType: string; // MIME type
  fileName: string;    // markdown에 삽입되는 표시 이름
  fileSize: number;    // byte 수
  url: string;         // 최종 public URL
};
```

**생략하면:** 첨부 UI는 표시될 수 있지만, 업로드 관련 동작은 비활성 상태로 남아야 합니다.

---

### `uploadVideo`

비디오 파일을 업로드하며, 선택적으로 진행률 표시와 취소를 지원합니다.

```ts
type UploadEditorVideo = (payload: {
  contentType: EditorContentType;
  file: File;
  onProgress?: (percentage: number) => void;
  signal?: AbortSignal;
}) => Promise<string>;
```

**`onProgress`** — 0–100 범위의 진행률을 전달받습니다. 업로드 UI의 progress bar와 연결할 때 사용합니다.

**`signal`** — `fetch()`나 업로드 SDK에 그대로 전달해 취소를 지원할 수 있습니다. 사용자가 업로드를 취소하면 editor가 `signal.abort()`를 호출합니다.

**생략하면:** 비디오 helper는 URL 삽입 중심 흐름으로 동작합니다.

---

### `fetchLinkPreviewMeta`

붙여 넣은 URL의 OG/metadata를 가져와 preview 카드를 렌더링할 수 있게 합니다.

```ts
type FetchLinkPreviewMeta = (
  url: string,
  signal?: AbortSignal,
) => Promise<LinkEmbedData | null>;
```

이 함수는 사용자가 URL을 붙여 넣었을 때 preview 카드 생성 가능성을 판단하는 과정에서 호출됩니다. 일반적인 구현 흐름은 아래와 같습니다.

1. editor에서 전달한 URL을 받습니다.
2. 클라이언트에서 직접 외부 OG endpoint를 호출하지 말고, 서버 route를 통해 proxy 합니다.
3. preview를 만들 수 없거나 요청이 중단된 경우 `null`을 반환합니다.

**생략하면:** link preview는 일반 링크 렌더링으로 fallback 됩니다.

---

### `resolveAttachmentHref`

markdown에 저장된 href를 host 앱이 실제로 이동해야 할 최종 URL로 해석합니다.

```ts
type ResolveAttachmentHref = (payload: {
  fileName: string;
  href: string;
}) => string | null;
```

**필요한 경우:** 앱이 첨부 URL을 상대 경로, signed token path, 논리 identifier 형태로 저장한다면 이 adapter로 렌더 시점에 최종 URL을 해석할 수 있습니다.

`null`을 반환하면 링크는 렌더링되지 않습니다.

**생략하면:** renderer는 markdown에 들어 있는 원래 `href`를 그대로 사용합니다.

---

### `renderImage`

기본 `<img>` 대신 host가 제공하는 이미지 primitive로 이미지 노드를 렌더링합니다.

```ts
type HostImageRenderProps = {
  alt: string;
  className?: string;
  fill?: boolean;
  sizes?: string;
  src: PreviewImageSource;
};

type HostImageRenderer = (props: HostImageRenderProps) => React.ReactNode;
```

**`fill`** — 이미지가 절대 위치 기반 프레임을 채워야 할 때 `true`가 됩니다. 예를 들어 gallery card 안의 이미지가 이런 경우에 해당합니다. Next.js `<Image>`를 쓴다면 `fill`을 그대로 전달하면 됩니다.

**`src`** — 단순 문자열 URL이거나 `.src` 문자열 속성을 가진 객체입니다. Next.js `<Image>`에 전달할 때는 먼저 정규화합니다.

```tsx
// Next.js example
const adapters = {
  renderImage: ({ alt, className, fill, sizes, src }) => (
    <Image
      alt={alt}
      className={className}
      fill={fill}
      sizes={sizes}
      src={typeof src === 'string' ? src : src.src}
    />
  ),
};
```

**생략하면:** 패키지는 기본 `<img>` 기반 렌더러를 사용합니다.

---

### `imageViewerLabels`

기본 이미지 뷰어 modal에서 사용하는 ARIA label과 문구를 교체합니다.

```ts
type MarkdownImageViewerLabels = {
  actionBarAriaLabel: string;
  closeAriaLabel: string;
  fitToScreenAriaLabel: string;
  imageViewerAriaLabel?: string;
  locateSourceAriaLabel: string;
  nextAriaLabel: string;
  openAriaLabel: string;
  previousAriaLabel: string;
  selectForFrameAriaLabel: string;
  selectForFrameLabel: string;
  thumbnailListAriaLabel: string;
  zoomInAriaLabel: string;
  zoomOutAriaLabel: string;
};
```

`adapters` prop는 `Partial<MarkdownImageViewerLabels>`를 받으므로, 필요한 문구만 부분적으로 교체하면 됩니다.

**생략하면:** 패키지가 기본 영문 label을 사용합니다.

---

## 빠른 통합 체크리스트

첫 통합에서는 아래 순서로 adapter를 연결하는 구성이 일반적입니다.

1. `uploadImage` — 이미지 업로드가 실제 public URL을 생성하도록 연결
2. `resolveAttachmentHref` — 첨부 링크가 host 라우팅 규칙을 따르도록 연결
3. `fetchLinkPreviewMeta` — link embed가 일반 링크 대신 preview 카드로 보이도록 연결
4. `uploadFile` — 첨부 업로드가 실제 메타데이터를 반환하도록 연결
5. `uploadVideo` — 파일 기반 비디오 업로드가 필요한 경우 연결
6. `renderImage` — 앱 전반에서 프레임워크 이미지 primitive를 사용하는 경우 일관성을 위해 연결

`imageViewerLabels`는 선택 사항이며, 이미지 뷰어 UI를 현지화하거나 문구를 바꿔야 할 때만 필요합니다.
