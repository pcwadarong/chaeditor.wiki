EN [[Host Adapters Reference]]

이 문서는 `chaeditor`에서 사용하는 adapter를 TypeScript 기준으로 정리한 레퍼런스입니다.
특정 adapter의 정확한 함수 시그니처, 파라미터 타입, 반환 형태가 필요할 때 참고합니다.

<br/>

## 언제 이 문서를 읽어야 하나

아래 상황이라면 이 문서를 먼저 보면 됩니다.

- host adapter가 필요하다는 판단은 끝났고, 이제 정확한 계약을 확인해야 하는 경우
- API route나 client adapter 레이어를 구현하면서 payload shape를 맞춰야 하는 경우
- editor와 renderer에서 어떤 adapter를 공유할 수 있는지 검토하는 경우

아직 단계별 통합 순서가 필요하다면 [[Next.js에서 chaeditor 붙이기]]부터 보는 편이 더 좋습니다.

<br/>

## 이 문서를 읽으면 얻을 수 있는 것

이 문서를 읽고 나면 아래를 이해할 수 있습니다.

- renderer adapter와 editor adapter의 차이
- adapter 계약에서 공통으로 쓰는 타입
- 각 adapter의 올바른 입력과 출력 형태
- 특정 adapter가 없을 때 패키지가 어떤 fallback 동작을 하는지

<br/>

## 두 가지 adapter 형태

패키지는 연결하는 surface에 따라 두 가지 adapter 타입을 제공합니다.

| Type                           | Used by                                |
| ------------------------------ | -------------------------------------- |
| `MarkdownRendererHostAdapters` | `MarkdownRenderer`와 읽기 전용 surface |
| `MarkdownEditorHostAdapters`   | `MarkdownEditor`, toolbar, embed modal |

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

<br/>

## 공통 타입

각 adapter 시그니처를 읽기 전에, 아래 공통 타입을 먼저 보면 이해가 쉬워집니다.

```ts
type EditorContentType = "article" | "project" | "resume";

type EditorImageUploadKind = "content" | "thumbnail";

type EditorAttachment = {
  contentType: string;
  fileName: string;
  fileSize: number;
  url: string;
};

type LinkEmbedData = {
  description: string;
  favicon: string | null;
  image: string | null;
  siteName: string;
  title: string;
  url: string;
};

type PreviewImageSource = string | { src: string };
```

<br/>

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

**`contentType`** — editor 문맥 (`'article'`, `'project'`, `'resume'`)입니다.
저장소 버킷, CDN prefix, 접근 정책을 구분해야 하는 제품에서는 이 값을 활용할 수 있습니다.

**`imageKind`** — `'content'`는 markdown 본문 이미지, `'thumbnail'`은 커버나 preview 이미지를 뜻합니다.
CDN 정책이나 후처리 파이프라인이 다르면 이 값을 기준으로 분기할 수 있습니다.

**생략하면:** 이미지 업로드 UI는 렌더링될 수 있지만, 파일 기반 이미지 삽입은 host 구현 없이는 완료되지 않습니다.

### `uploadFile`

첨부 파일을 업로드하고 editor가 markdown에 삽입할 첨부 메타데이터를 반환합니다.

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
  fileName: string; // markdown에 삽입되는 표시 이름
  fileSize: number; // byte 수
  url: string; // 최종 public URL
};
```

**생략하면:** 첨부 UI는 표시될 수 있지만, 업로드 관련 동작은 비활성 상태로 남아야 합니다.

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

**`onProgress`** — 0–100 범위의 진행률을 전달받습니다.
업로드 UI의 progress bar와 연결할 때 사용합니다.

**`signal`** — `fetch()`나 업로드 SDK에 그대로 전달해 취소를 지원할 수 있습니다.
사용자가 업로드를 취소하면 editor가 연결된 `AbortController`를 abort하여 이 `signal`이 발동합니다.

**생략하면:** 비디오 helper는 URL 삽입 중심 흐름으로 동작합니다.

### `fetchLinkPreviewMeta`

붙여 넣은 URL의 OG 또는 metadata를 가져와 preview 카드를 렌더링할 수 있게 합니다.

```ts
type FetchLinkPreviewMeta = (
  url: string,
  signal?: AbortSignal,
) => Promise<LinkEmbedData | null>;
```

구현 흐름은 보통 아래와 같습니다.

1. editor에서 전달한 URL을 받습니다.
2. 클라이언트에서 직접 외부 OG endpoint를 호출하지 말고, 서버 route를 통해 proxy 합니다.
3. preview를 만들 수 없거나 요청이 중단된 경우 `null`을 반환합니다.

**생략하면:** link preview는 일반 링크 렌더링으로 fallback 됩니다.

### `resolveAttachmentHref`

markdown에 저장된 href를 host 앱이 실제로 이동해야 할 최종 URL로 해석합니다.

```ts
type ResolveAttachmentHref = (payload: {
  fileName: string;
  href: string;
}) => string | null;
```

앱이 첨부 URL을 상대 경로, signed token path, 논리 identifier 형태로 저장한다면 이 adapter로 렌더 시점에 최종 URL을 해석할 수 있습니다.
`null`을 반환하면 markdown에 저장된 원래 `href`가 그대로 사용됩니다(첨부 카드와 다운로드 버튼은 계속 렌더링됩니다).

**생략하면:** renderer는 markdown에 들어 있는 원래 `href`를 그대로 사용합니다.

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

**`fill`** — 이미지가 절대 위치 기반 프레임을 채워야 할 때 `true`가 됩니다.
예를 들어 gallery card 안의 이미지가 이런 경우에 해당합니다.

**`src`** — 단순 문자열 URL이거나 `.src` 문자열 속성을 가진 객체입니다.
프레임워크 전용 이미지 컴포넌트에 전달할 때는 먼저 정규화합니다.

```tsx
const adapters = {
  renderImage: ({ alt, className, fill, sizes, src }) => (
    <Image
      alt={alt}
      className={className}
      fill={fill}
      sizes={sizes}
      src={typeof src === "string" ? src : src.src}
    />
  ),
};
```

**생략하면:** 패키지는 기본 `<img>` 기반 렌더러를 사용합니다.

### `imageViewerLabels`

기본 이미지 뷰어 modal에서 사용하는 라벨과 문구를 교체합니다.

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

이 prop은 `Partial<MarkdownImageViewerLabels>`를 받으므로 필요한 라벨만 덮어쓸 수 있습니다. 모든 필드는 문자열이며 `imageViewerAriaLabel`은 선택입니다.

기본 뷰어 UI는 유지하되, 문구를 제품 언어나 접근성 기준에 맞추고 싶을 때 사용합니다.

**생략하면:** 패키지 기본 라벨이 사용됩니다.

<br/>

## 자주 막히는 지점

### SDK 응답을 그대로 반환하는 경우

adapter는 스토리지 SDK나 API 응답 원문이 아니라, 패키지가 기대하는 계약 형태를 반환해야 합니다.
필요하다면 host layer에서 shape를 변환한 뒤 editor나 renderer에 넘깁니다.

### 외부 OG endpoint를 클라이언트에서 직접 호출하는 경우

`fetchLinkPreviewMeta`는 보통 host의 서버 route를 통해 구현하는 편이 안전합니다.
그래야 토큰, rate limit, 에러 정책을 앱이 직접 관리할 수 있습니다.

### Renderer adapter와 editor adapter를 완전히 별개로 취급하는 경우

`MarkdownEditorHostAdapters`는 `MarkdownRendererHostAdapters`를 확장합니다.
같은 앱에서 두 surface를 함께 쓴다면 공통 adapter를 먼저 정의하고 editor 전용 adapter를 추가하는 방식이 더 깔끔합니다.

