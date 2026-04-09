EN [[Integrating chaeditor in Next.js]]

이 문서는 `chaeditor`를 Next.js App Router 프로젝트에 처음 통합하는 사용자를 위한 실전 가이드입니다.
문서를 위에서부터 따라가면 어떤 파일을 만들고, 무엇을 먼저 확인해야 하는지, 어디에서 문제가 발생하기 쉬운지까지 한 흐름으로 파악할 수 있습니다.

이 가이드를 끝까지 따라가면 아래 상태까지 도달할 수 있습니다.

- `MarkdownRenderer`가 서버에서 정상 렌더링됨
- `MarkdownEditor`가 클라이언트에서 정상 입력됨
- 이미지, 파일, 비디오 업로드 route가 연결됨
- 링크를 붙여 넣었을 때 OG preview 카드가 뜸
- 배포 전에 무엇을 확인해야 하는지 알 수 있음

## 이 문서를 먼저 보면 좋은 경우

- `createDefaultHostAdapters()`를 처음 사용한다
- 업로드 route를 어디에 두어야 할지 아직 기준이 없다
- OG 카드나 preview 카드 연결 방식이 불분명하다
- host 앱이 어느 범위까지 구현해야 하는지 먼저 정리하고 싶다

## 지원 요약

- `chaeditor`는 Next.js에서 사용할 수 있는 React 패키지입니다.
- 별도의 Next 전용 패키지는 없습니다.
- 패키지는 한 번 설치한 뒤 아래 subpath entrypoint를 선택해 사용합니다.
  - `chaeditor/react`
  - `chaeditor/core`
  - `chaeditor/default-host`
  - `chaeditor/panda-primitives`
  - `chaeditor/styles.css`

## 서버 / 클라이언트 경계

기준은 아래처럼 잡으면 됩니다.

| Surface | Next.js에서의 사용 방식 |
| --- | --- |
| `MarkdownRenderer` | 서버 친화적 |
| `MarkdownEditor` | client component |
| `MarkdownToolbar` | client component |
| `chaeditor/core` | 공용 로직, 서버 안전 유틸 |
| embed helper, modal, popover 계열 | client component |

실제 통합에서는 보통 아래 기준을 따릅니다.

- 가능하면 렌더링은 서버에서
- 작성 UI는 client boundary 안에서
- upload, href 해석, preview metadata는 앱 쪽에서 소유

첫 통합 단계에서는 아래 기준만 먼저 기억해도 충분합니다.

- editor UI는 client component
- upload와 preview 조회는 app route
- renderer는 server에서도 안전하게 사용 가능

## 가장 짧은 추천 경로

처음 통합할 때는 아래 순서를 권장합니다.

1. 전역 CSS를 먼저 붙입니다.
2. `MarkdownRenderer`와 `MarkdownEditor`를 한 번씩 띄워 봅니다.
3. 기본 입력이 되는 것을 확인한 뒤 adapter를 붙입니다.
4. `createDefaultHostAdapters()`를 쓴다면 route 파일 4개를 만듭니다.
5. 이미지 업로드, 파일 첨부, 링크 붙여넣기를 각각 한 번씩 테스트합니다.

## App Router 기본 구성

### 1. 기본 스타일 import

루트 layout이나 글로벌 엔트리에서 한 번만 불러옵니다.

```tsx
import 'chaeditor/styles.css';
```

### 2. 서버 컴포넌트에서 `MarkdownRenderer` 사용

```tsx
import { MarkdownRenderer } from 'chaeditor/react';

type Props = {
  markdown: string;
};

const ArticleBody = async ({ markdown }: Props) => {
  return <MarkdownRenderer markdown={markdown} />;
};

export default ArticleBody;
```

### 3. 클라이언트 컴포넌트에서 `MarkdownEditor` 사용

```tsx
'use client';

import { useState } from 'react';

import { MarkdownEditor } from 'chaeditor/react';

const EditorClient = () => {
  const [value, setValue] = useState('');

  return <MarkdownEditor contentType="article" onChange={setValue} value={value} />;
};

export default EditorClient;
```

## Host adapter 소유권

`chaeditor`는 host 쪽 책임을 명확히 분리하는 방향으로 설계되어 있습니다.

아래는 앱 바깥으로 두지 말고 앱 쪽에서 소유합니다.

- 파일 업로드
- 비디오 업로드
- 이미지 업로드
- href 해석
- 링크 미리보기 메타데이터
- 제품별 이미지 렌더링

이렇게 해야 저장소, API, 라우팅 스택이 다른 제품에서도 editor 패키지를 재사용할 수 있습니다.

정리하면 역할 분리는 아래입니다.

- `chaeditor`는 UI와 markdown 규칙을 제공
- host app은 storage, auth, DB, CDN URL, preview fetch 정책을 소유

즉 “어디에 저장할지”, “어떤 URL을 최종 markdown에 넣을지”는 앱이 결정하고, editor는 그 결과만 사용합니다.

## 권장 통합 패턴

추천 흐름:

1. 서버 route 또는 server action이 업로드와 저장을 처리
2. client editor는 host adapter를 호출
3. renderer는 렌더링이나 메타데이터 조회에서만 host adapter를 사용

## 파일 배치부터 보고 시작하기

`createDefaultHostAdapters()` 기준으로는 보통 아래 구조로 시작하면 됩니다.

```text
app/
  layout.tsx
  article/
    page.tsx
    EditorClient.tsx
  api/
    attachments/
      route.ts
    images/
      route.ts
    videos/
      route.ts
    link-preview/
      route.ts
```

최소 시작 구성은 아래 세 파일입니다.

- `app/layout.tsx`: 전역 CSS import
- `app/article/EditorClient.tsx`: editor 연결
- `app/api/link-preview/route.ts`: preview 카드 연결

이미지, 파일, 비디오 업로드는 필요한 시점에 나머지 route를 추가하면 됩니다.

## `createDefaultHostAdapters()`를 쓰는 route 관례

가장 짧게 연결하려면 `chaeditor/default-host`의 `createDefaultHostAdapters()`를 사용하면 됩니다.

```tsx
'use client';

import { useState } from 'react';

import { createDefaultHostAdapters } from 'chaeditor/default-host';
import { MarkdownEditor } from 'chaeditor/react';

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState('');

  return (
    <MarkdownEditor
      adapters={adapters}
      contentType="article"
      onChange={setValue}
      value={value}
    />
  );
};

export default EditorClient;
```

이 helper를 쓰면 앱 쪽에 아래 파일이 있어야 합니다.

- `app/api/attachments/route.ts`
- `app/api/images/route.ts`
- `app/api/videos/route.ts`
- `app/api/link-preview/route.ts`

이 helper의 장점은 editor 쪽 코드를 간결하게 유지하면서, host 고유 로직을 route 파일로 분리하기 쉽다는 점입니다.
반대로 이미 사내 API 경로가 고정되어 있다면 helper에 맞추기보다 adapter를 직접 구성하는 편이 더 적절할 수 있습니다.

요청과 응답 shape는 아래 기준입니다.

| 파일 | Method | 요청 | 응답 JSON |
| --- | --- | --- | --- |
| `app/api/attachments/route.ts` | `POST` | `file`, `contentType`가 들어 있는 `multipart/form-data` | `{ url, fileName, fileSize, contentType }` |
| `app/api/images/route.ts` | `POST` | `file`, `contentType`, `imageKind`가 들어 있는 `multipart/form-data` | `{ url }` |
| `app/api/videos/route.ts` | `POST` | `file`, `contentType`가 들어 있는 `multipart/form-data` | `{ url }` |
| `app/api/link-preview/route.ts` | `GET` | `?url=...` query string | `{ title, description, siteName, image, favicon, url }` |

이미 앱에 다른 route 이름이 있다면 아래 둘 중 하나로 가면 됩니다.

- `createDefaultHostAdapters()` 대신 adapter를 직접 구성해서 넘기기
- preview 카드만 필요하면 `createFetchLinkPreviewMeta({ endpoint: '/your-route' })`만 연결하기

## Step 1. 전역 CSS를 붙입니다

보통은 `app/layout.tsx`에서 시작합니다.

```tsx
import 'chaeditor/styles.css';

import type { ReactNode } from 'react';

type Props = {
  children: ReactNode;
};

const RootLayout = ({ children }: Props) => {
  return (
    <html lang="ko">
      <body>{children}</body>
    </html>
  );
};

export default RootLayout;
```

math를 렌더링하지 않거나 KaTeX CSS를 이미 앱에서 관리하고 있다면 `styles-lite.css`를 사용할 수 있습니다.
다만 첫 통합 기준에서는 `styles.css`를 권장합니다.

## Step 2. adapter 없이 editor를 먼저 띄워 봅니다

처음부터 업로드와 preview까지 한 번에 연결하면 원인 분리가 어려워질 수 있습니다.
먼저 입력과 기본 UI가 동작하는 상태를 확인해 두면 이후 문제를 훨씬 빠르게 분리할 수 있습니다.

`app/article/EditorClient.tsx`

```tsx
'use client';

import { useState } from 'react';

import { MarkdownEditor } from 'chaeditor/react';

const EditorClient = () => {
  const [value, setValue] = useState('# Hello chaeditor');

  return <MarkdownEditor contentType="article" onChange={setValue} value={value} />;
};

export default EditorClient;
```

여기까지에서 먼저 확인할 것:

- toolbar가 보이는지
- 입력한 markdown이 state에 반영되는지
- popover나 dialog 같은 기본 UI가 깨지지 않는지

## Step 3. adapter를 붙입니다

기본 입력이 되는 것을 확인한 뒤에 host adapter를 연결합니다.

`app/article/EditorClient.tsx`

```tsx
'use client';

import { useState } from 'react';

import { createDefaultHostAdapters } from 'chaeditor/default-host';
import { MarkdownEditor } from 'chaeditor/react';

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState('');

  return (
    <MarkdownEditor
      adapters={adapters}
      contentType="article"
      onChange={setValue}
      value={value}
    />
  );
};

export default EditorClient;
```

이 시점부터는 아래 route 파일들이 실제로 있어야 기능이 끝까지 동작합니다.

## 실제 파일 예시: `app/api/link-preview/route.ts`

`chaeditor/core`에서 `extractEmbedMetaFromHtml()`를 공개하므로 route를 짧게 유지할 수 있습니다.

```ts
import { NextRequest, NextResponse } from 'next/server';

import { extractEmbedMetaFromHtml } from 'chaeditor/core';

export const GET = async (request: NextRequest) => {
  const url = request.nextUrl.searchParams.get('url');

  if (!url) {
    return NextResponse.json({ error: 'Missing url' }, { status: 400 });
  }

  const response = await fetch(url, {
    headers: {
      'user-agent': 'chaeditor-link-preview/1.0',
    },
  });

  if (!response.ok) {
    return NextResponse.json({ error: 'Link preview request failed' }, { status: 502 });
  }

  const html = await response.text();

  return NextResponse.json(extractEmbedMetaFromHtml(url, html));
};
```

이 route는 사용자가 일반 웹 링크를 붙여 넣었을 때 preview 카드를 만들기 위해 호출됩니다.
즉 카드가 안 뜬다면 가장 먼저 이 파일이 존재하는지, `GET ?url=...`가 JSON을 잘 돌려주는지 확인하면 됩니다.

## 실제 파일 예시: `app/api/images/route.ts`

저장소와 영속성은 앱 쪽 책임입니다. 패키지는 최종 public URL만 기대합니다.

```ts
import { NextResponse } from 'next/server';

export const POST = async (request: Request) => {
  const formData = await request.formData();
  const file = formData.get('file');
  const contentType = formData.get('contentType');
  const imageKind = formData.get('imageKind');

  if (!(file instanceof File)) {
    return NextResponse.json({ error: 'Missing file' }, { status: 400 });
  }

  // TODO: 여기서 실제 storage provider로 업로드합니다.
  // contentType과 imageKind를 경로 규칙이나 최적화 정책에 활용할 수 있습니다.
  const publicUrl = `https://cdn.example.com/images/${encodeURIComponent(file.name)}`;

  return NextResponse.json({
    contentType,
    imageKind,
    url: publicUrl,
  });
};
```

같은 패턴으로 아래도 구현하면 됩니다.

- `app/api/attachments/route.ts`는 `{ url, fileName, fileSize, contentType }`를 반환
- `app/api/videos/route.ts`는 `{ url }`를 반환

## Step 4. 업로드 route를 구현합니다

실무에서는 이미지 route 하나를 먼저 끝내고, 그 패턴을 첨부 파일과 비디오로 복제하는 방식이 가장 빠릅니다.

업로드 route에서 꼭 기억할 점:

- 응답 `url`은 브라우저에서 실제로 접근 가능한 public URL이어야 합니다.
- editor는 storage provider를 모르기 때문에, 내부 버킷 경로보다 최종 public URL이 중요합니다.
- DB 저장은 선택 사항이지만, editor가 즉시 쓰는 값은 route 응답 JSON입니다.

첨부 파일 route는 보통 아래처럼 구현하면 충분합니다.

```ts
return NextResponse.json({
  contentType: file.type,
  fileName: file.name,
  fileSize: file.size,
  url: publicUrl,
});
```

## Step 5. preview route를 구현합니다

preview route는 길지 않지만 UX 체감에는 꽤 중요합니다.
링크를 붙여 넣었는데 카드가 비어 있으면 editor가 덜 연결된 느낌을 주기 쉽기 때문입니다.

최소 구현 기준은 아래 정도면 충분합니다.

- `?url=...`를 받는다
- 해당 URL의 HTML을 fetch 한다
- `extractEmbedMetaFromHtml()`로 title, description, image, favicon, siteName을 뽑는다
- JSON으로 반환한다

운영 환경에서는 아래도 같이 고려하면 좋습니다.

- SSRF 방지
- timeout
- 허용 도메인 또는 차단 도메인
- user-agent 설정
- 캐싱

## Step 6. 연결이 끝났는지 확인합니다

문서만 따라 쓰고 끝내지 말고, 아래를 실제로 눌러 봐야 합니다.

- editor에 텍스트를 입력했을 때 값이 정상 반영된다
- 이미지를 첨부했을 때 markdown과 업로드 URL이 생성된다
- 파일 첨부 시 다운로드 링크가 생성된다
- 비디오 첨부 시 public URL이 삽입된다
- 일반 웹 링크를 붙여 넣었을 때 preview 카드가 뜬다
- math를 렌더링한다면 수식이 깨지지 않는다

배포 전에는 packed tarball 기준 smoke test까지 해두면 더 안전합니다.
이 부분은 `CONTRIBUTING.ko.md`의 배포 민감 변경 섹션을 같이 보면 됩니다.

## 자주 막히는 지점

- preview 카드가 안 뜬다
  - `app/api/link-preview/route.ts`가 없거나 응답 JSON shape가 안 맞는 경우가 많습니다.
- 업로드는 되는데 렌더링이 깨진다
  - 응답 `url`이 브라우저에서 접근할 수 없는 내부 주소일 수 있습니다.
- math가 깨진다
  - `styles-lite.css`를 쓰면서 `katex/dist/katex.min.css`를 같이 import하지 않은 경우가 많습니다.
- 로컬에선 되는데 소비자 앱에서만 깨진다
  - `pnpm link` 대신 packed tarball smoke test를 해보는 편이 정확합니다.
  - asset, CSS, 폰트, export map 문제는 pack 이후에 드러나는 경우가 있습니다.

## 참고

- 이미 자체 디자인 시스템이 있다면, 번들된 Panda primitive shell보다 `primitiveRegistry`를 쓰는 쪽이 자연스럽습니다.
- 서버에서 markdown renderer만 필요하다면 editor surface 없이 `chaeditor/react`와 `chaeditor/styles.css`만 써도 됩니다.