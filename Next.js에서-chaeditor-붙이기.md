EN [[Integrating chaeditor in Next.js]]

이 문서는 `chaeditor`를 Next.js App Router 프로젝트에 처음 통합하는 사용자를 위한 실전 가이드입니다.
어떤 파일을 만들고, 어떤 경계에서 host 구현을 넣어야 하는지, 배포 전 무엇을 확인해야 하는지까지 한 흐름으로 설명합니다.

## 언제 이 문서를 읽어야 하나

아래 상황이라면 이 문서부터 보는 편이 좋습니다.

- `MarkdownEditor`나 `MarkdownRenderer`를 Next.js App Router 앱에 처음 붙이는 경우
- 어떤 파일을 어디에 만들어야 하는지 먼저 알고 싶은 경우
- 업로드나 preview fetch 연결 기준이 아직 모호한 경우
- 계약 설명보다 실제 설정 순서를 우선 보고 싶은 경우

## 이 문서를 읽으면 얻을 수 있는 것

이 가이드를 끝까지 따라가면 아래 상태까지 도달할 수 있습니다.

- `MarkdownRenderer`가 서버에서 정상 렌더링됨
- `MarkdownEditor`가 클라이언트에서 정상 입력됨
- 이미지, 파일, 비디오 업로드 route가 연결됨
- 링크를 붙여 넣었을 때 OG preview 카드가 뜸
- 배포 전에 무엇을 확인해야 하는지 알 수 있음

## 지원 요약

- `chaeditor`는 Next.js에서 사용할 수 있는 React 패키지입니다
- 별도의 Next 전용 패키지는 없습니다
- 패키지는 한 번 설치한 뒤 아래 subpath entrypoint를 선택해 사용합니다
  - `chaeditor/react`
  - `chaeditor/core`
  - `chaeditor/default-host`
  - `chaeditor/panda-primitives`
  - `chaeditor/styles.css`

## 서버 / 클라이언트 경계

기준은 아래처럼 잡으면 됩니다.

| Surface                           | Next.js에서의 사용 방식   |
| --------------------------------- | ------------------------- |
| `MarkdownRenderer`                | 서버 친화적               |
| `MarkdownEditor`                  | client component          |
| `MarkdownToolbar`                 | client component          |
| `chaeditor/core`                  | 공용 로직, 서버 안전 유틸 |
| embed helper, modal, popover 계열 | client component          |

실제 통합에서는 보통 아래 기준을 따릅니다.

- 가능하면 렌더링은 서버에서
- 작성 UI는 client boundary 안에서
- upload, href 해석, preview metadata는 앱 쪽에서 소유

## 가장 짧은 추천 경로

처음 통합할 때는 아래 순서를 권장합니다.

1. 전역 CSS를 먼저 붙입니다
2. `MarkdownRenderer`와 `MarkdownEditor`를 한 번씩 띄워 봅니다
3. 기본 입력이 되는 것을 확인한 뒤 adapter를 붙입니다
4. `createDefaultHostAdapters()`가 필요하면 그다음 route 파일을 만듭니다
5. 이미지 업로드, 파일 첨부, 링크 붙여넣기를 각각 한 번씩 테스트합니다

## App Router 기본 구성

### 1. 기본 스타일 import

루트 layout이나 글로벌 엔트리에서 한 번만 불러옵니다.

```tsx
import "chaeditor/styles.css";
```

### 2. 서버 컴포넌트에서 `MarkdownRenderer` 사용

```tsx
import { MarkdownRenderer } from "chaeditor/react";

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
"use client";

import { useState } from "react";

import { MarkdownEditor } from "chaeditor/react";

const EditorClient = () => {
  const [value, setValue] = useState("");

  return (
    <MarkdownEditor contentType="article" onChange={setValue} value={value} />
  );
};

export default EditorClient;
```

## Host adapter 소유권

`chaeditor`는 패키지 소유 UI와 host 소유 애플리케이션 동작을 명확히 분리하는 방향으로 설계되어 있습니다.
앱 쪽에서 소유해야 하는 것은 아래와 같습니다.

- 파일 업로드
- 비디오 업로드
- 이미지 업로드
- href 해석
- 링크 미리보기 메타데이터
- 제품별 이미지 렌더링

이렇게 해야 저장소, API, 라우팅 스택이 다른 제품에서도 editor 패키지를 재사용할 수 있습니다.

## 권장 파일 구조

`createDefaultHostAdapters()` 기준으로는 아래 구조에서 시작하면 가장 단순합니다.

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

## `createDefaultHostAdapters()` route 관례

가장 짧게 연결하려면 `chaeditor/default-host`의 `createDefaultHostAdapters()`를 사용하면 됩니다.

```tsx
"use client";

import { useState } from "react";

import { createDefaultHostAdapters } from "chaeditor/default-host";
import { MarkdownEditor } from "chaeditor/react";

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState("");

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

이 helper는 아래 파일을 기대합니다.

- `app/api/attachments/route.ts`
- `app/api/images/route.ts`
- `app/api/videos/route.ts`
- `app/api/link-preview/route.ts`

대표적인 요청과 응답 형태는 아래와 같습니다.

| 파일                            | Method | 요청                                                          | 응답 JSON                                               |
| ------------------------------- | ------ | ------------------------------------------------------------- | ------------------------------------------------------- |
| `app/api/attachments/route.ts`  | `POST` | `multipart/form-data` 안의 `file`, `contentType`              | `{ url, fileName, fileSize, contentType }`              |
| `app/api/images/route.ts`       | `POST` | `multipart/form-data` 안의 `file`, `contentType`, `imageKind` | `{ url }`                                               |
| `app/api/videos/route.ts`       | `POST` | `multipart/form-data` 안의 `file`, `contentType`              | `{ url }`                                               |
| `app/api/link-preview/route.ts` | `GET`  | `?url=...` query string                                       | `{ title, description, siteName, image, favicon, url }` |

앱에 이미 다른 route 이름이 있다면 helper 규칙에 맞추기보다 adapter를 직접 정의하는 편이 더 적절할 수 있습니다.

## 자주 막히는 지점

### Adapter보다 editor mount를 먼저 확인하지 않는 경우

처음부터 host API까지 한 번에 붙이면 원인을 분리하기 어려워집니다.
먼저 editor와 renderer 자체가 정상적으로 뜨는지 확인한 뒤 adapter를 붙이는 편이 안전합니다.

### `createDefaultHostAdapters()`를 필수 계약처럼 이해하는 경우

이 helper는 빠른 시작용 도구이지, 패키지 계약 자체는 아닙니다.
이미 앱 쪽 API shape가 안정되어 있다면 adapter를 직접 구성하는 방식이 더 명확할 수 있습니다.

### 업로드 정책을 패키지 쪽에 남겨두는 경우

스토리지 목적지, 인증, CDN 정책, 저장 방식은 host 앱 책임입니다.
패키지에는 최종 URL과 preview metadata만 전달하면 됩니다.

## 함께 보면 좋은 문서

- [[Host Adapter 레퍼런스]]
- [[무엇을 어디서 import하면 되나]]
- [[스타일 붙이기]]
- [[릴리즈 전 체크리스트]]
