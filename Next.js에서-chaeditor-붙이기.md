[English](../nextjs-integration.md) | 한국어

이 문서는 `chaeditor`를 Next.js App Router 프로젝트에서 어떻게 쓰는지 설명합니다.

## 지원 요약

- `chaeditor`는 Next.js에서 사용할 수 있는 React 패키지입니다.
- 별도의 Next 전용 패키지는 없습니다.
- 패키지는 한 번 설치하고 아래 subpath를 필요에 따라 소비합니다.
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

실무적으로는:

- 가능하면 렌더링은 서버에서
- 작성 UI는 client boundary 안에서
- upload, href 해석, preview metadata는 앱 쪽에서 소유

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

## 권장 통합 패턴

추천 흐름:

1. 서버 route 또는 server action이 업로드와 저장을 처리
2. client editor는 host adapter를 호출
3. renderer는 렌더링이나 메타데이터 조회에서만 host adapter를 사용

## 참고

- 이미 자체 디자인 시스템이 있다면, 번들된 Panda primitive shell보다 `primitiveRegistry`를 쓰는 쪽이 자연스럽습니다.
- 서버에서 markdown renderer만 필요하다면 editor surface 없이 `chaeditor/react`와 `chaeditor/styles.css`만 써도 됩니다.
