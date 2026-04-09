EN [[Choosing import paths]]

이 문서는 publish된 각 entrypoint의 역할과 선택 기준을 정리합니다.
프레임워크별 통합보다 패키지 구조 자체를 먼저 이해해야 할 때 참고하면 좋습니다.

## 언제 이 문서를 읽어야 하나

아래 상황이라면 이 문서부터 보는 편이 좋습니다.

- 앱에 어떤 subpath를 가져와야 할지 아직 결정하지 못한 경우
- 팀에 패키지 표면을 설명하기 전에 큰 그림을 먼저 정리해야 하는 경우
- 특정 helper가 `react`, `core`, `default-host`, CSS entrypoint 중 어디에 속하는지 확인해야 하는 경우

## 이 문서를 읽으면 얻을 수 있는 것

이 문서를 읽고 나면 아래를 판단할 수 있습니다.

- editor, renderer, 로직 전용 사용에 맞는 entrypoint
- `styles.css`와 `styles-lite.css` 중 어떤 경로가 맞는지
- 필수로 보는 surface와 선택적으로 붙이는 surface의 구분
- 루트 `chaeditor` import 대신 subpath import를 써야 하는 이유

## 설치 방식

`chaeditor`는 한 번만 설치합니다.
subpath를 별도 패키지처럼 설치하는 구조는 아닙니다.

```bash
npm install react react-dom chaeditor
```

설치 후에는 필요한 entrypoint만 선택해 import합니다.
앱 코드에서는 루트 `chaeditor`보다 `chaeditor/react`, `chaeditor/core`를 우선 사용하는 구성을 권장합니다.

## Entry points

| Import 경로                  | 제공 내용                                                               | 대표 사용 사례                                               | 선택 여부   |
| ---------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------ | ----------- |
| `chaeditor/react`            | React 컴포넌트와 registry                                               | editor, renderer, toolbar 통합                               | 사실상 기본 |
| `chaeditor/core`             | 순수 유틸과 공개 계약                                                   | markdown 유틸, theme vars, 서버 안전 로직                    | 사실상 기본 |
| `chaeditor/default-host`     | 번들된 host helper와 `createDefaultHostAdapters()` 같은 optional helper | 빠른 시작, 데모, route 관례 기반 연결                        | 선택        |
| `chaeditor/panda-primitives` | 번들된 Panda primitive shell                                            | 기본 primitive를 재사용하거나 감쌀 때                        | 선택        |
| `chaeditor/styles.css`       | 번들된 스타일, theme token, KaTeX 스타일, KaTeX 폰트                    | 가장 안전한 기본 스타일 경로                                 | 선택        |
| `chaeditor/styles-lite.css`  | KaTeX 런타임 스타일이 빠진 번들 스타일과 theme token                    | host가 KaTeX CSS를 직접 관리하거나 math를 렌더링하지 않을 때 | 선택        |

## 권장 조합

### 기본 editor

- `chaeditor/react`
- `chaeditor/styles.css`

### 더 가벼운 CSS로 editor를 쓸 때

- `chaeditor/react`
- `chaeditor/styles-lite.css`
- math를 렌더링하면 `katex/dist/katex.min.css`도 함께 import

### renderer만 사용할 때

- `chaeditor/react`
- `chaeditor/styles.css`

### 로직만 사용할 때

- `chaeditor/core`

### 기본 host helper까지 사용할 때

- `chaeditor/react`
- `chaeditor/default-host`
- `chaeditor/styles.css`

### host 디자인 시스템과 함께 쓸 때

- `chaeditor/react`
- `chaeditor/core`
- 필요하면 `chaeditor/styles.css`
- `chaeditor/panda-primitives`는 기본 Panda shell을 재사용하고 싶을 때만 사용

## CSS entrypoint

### `chaeditor/styles.css`

이 경로를 권장하는 경우:

- 추가 설정 없이 패키지 기본 스타일을 바로 쓰고 싶을 때
- math를 렌더링할 때
- KaTeX CSS와 폰트를 따로 관리하고 싶지 않을 때

### `chaeditor/styles-lite.css`

이 경로를 권장하는 경우:

- 앱에서 math를 렌더링하지 않을 때
- 이미 앱 전역에서 `katex/dist/katex.min.css`를 import하고 있을 때
- CSS 번들을 조금 더 가볍게 가져가고 싶을 때

`chaeditor/styles-lite.css`를 쓰면서 math를 렌더링한다면 아래 import가 추가로 필요합니다.

```tsx
import "katex/dist/katex.min.css";
```

## Tree-shaking 기준

선택적 사용은 아래 기준으로 동작합니다.

- subpath import
- bundler tree-shaking

즉 여러 npm 패키지를 따로 설치하는 방식이 아닙니다.
루트 `chaeditor` import는 호환용으로 유지되지만, 예시나 실제 앱 코드에서는 기본 선택지로 권장하지 않습니다.

## Import 예시

### React surface

```tsx
import {
  MarkdownEditor,
  MarkdownRenderer,
  MarkdownToolbar,
} from "chaeditor/react";
```

### Core helpers

```ts
import {
  createChaeditorThemeVars,
  parseRichMarkdownSegments,
} from "chaeditor/core";
```

### Default host helpers

```ts
import { createDefaultHostAdapters } from "chaeditor/default-host";

const adapters = createDefaultHostAdapters();
```

### Panda primitives

```ts
import {
  Button,
  createPandaMarkdownPrimitiveRegistry,
} from "chaeditor/panda-primitives";
```

## 자주 막히는 지점

### subpath를 별도 패키지처럼 오해하는 경우

subpath는 설치 단위가 아니라 import 경로입니다.
패키지는 한 번 설치하고, 코드에서 필요한 경로를 선택하면 됩니다.

### 예시 코드가 루트 `chaeditor` import로 시작하는 경우

루트 entrypoint는 호환성을 위해 남아 있지만, 새 통합에서는 subpath가 더 명확합니다.
문서와 앱 코드에서는 가능한 한 subpath를 우선합니다.

### `styles-lite.css`를 쓰면서 KaTeX CSS를 빼먹는 경우

math를 렌더링하면서 `styles-lite.css`를 선택했다면, KaTeX CSS는 host가 직접 import해야 합니다.
그 import가 없으면 수식은 렌더링되더라도 모양이 깨집니다.

## 함께 보면 좋은 문서

- [[스타일 붙이기]]
- [[Next.js에서 chaeditor 붙이기]]
- [[Host Adapter 레퍼런스]]
- [[릴리즈 전 체크리스트]]
