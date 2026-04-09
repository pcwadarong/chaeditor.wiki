[English](../package-surface-and-import-matrix.md) | 한국어

이 문서는 publish된 각 entrypoint가 무엇을 위한 것인지, 언제 import해야 하는지 정리합니다.

## 설치 방식

`chaeditor`는 한 번만 설치합니다.
subpath를 별도 패키지처럼 설치하는 구조는 아닙니다.

```bash
npm install react react-dom chaeditor
```

그다음 필요한 entrypoint만 골라 import합니다.

## Entry points

| Import 경로 | 제공 내용 | 대표 사용 사례 | 선택 여부 |
| --- | --- | --- | --- |
| `chaeditor/react` | React 컴포넌트와 registry | editor, renderer, toolbar 통합 | 필수에 가까움 |
| `chaeditor/core` | 순수 유틸과 공개 계약 | markdown 유틸, theme vars, 서버 안전 로직 | 필수에 가까움 |
| `chaeditor/default-host` | 번들된 기본 upload adapter | 빠른 시작, 데모 | 선택 |
| `chaeditor/panda-primitives` | 번들된 Panda primitive shell | 기본 primitive를 재사용하거나 감쌀 때 | 선택 |
| `chaeditor/styles.css` | 번들된 스타일, theme token, KaTeX 스타일, KaTeX 폰트 | 가장 안전한 기본 스타일 경로 | 선택 |
| `chaeditor/styles-lite.css` | KaTeX 런타임 스타일이 빠진 번들 스타일과 theme token | host가 KaTeX CSS를 관리하거나 math를 렌더링하지 않을 때 | 선택 |

## 권장 조합

### 기본 editor

- `chaeditor/react`
- `chaeditor/styles.css`

### renderer만 사용할 때

- `chaeditor/react`
- `chaeditor/styles.css`

### 로직만 사용할 때

- `chaeditor/core`

### 기본 upload adapter까지 사용할 때

- `chaeditor/react`
- `chaeditor/default-host`
- `chaeditor/styles.css`

### host 디자인 시스템과 함께 쓸 때

- `chaeditor/react`
- `chaeditor/core`
- 필요하면 `chaeditor/styles.css`
- `chaeditor/panda-primitives`는 기본 Panda shell을 재사용하고 싶을 때만 사용

## Tree-shaking 기준

선택적 사용은 아래 기준입니다.

- subpath import
- bundler tree-shaking

즉 여러 npm 패키지를 따로 설치하는 방식이 아닙니다.

## Import 예시

### React surface

```tsx
import { MarkdownEditor, MarkdownRenderer, MarkdownToolbar } from 'chaeditor/react';
```

### Core helpers

```ts
import { createChaeditorThemeVars, parseRichMarkdownSegments } from 'chaeditor/core';
```

### Default host adapters

```ts
import { uploadEditorFile, uploadEditorImage, uploadEditorVideo } from 'chaeditor/default-host';
```

### Panda primitives

```ts
import { Button, createPandaMarkdownPrimitiveRegistry } from 'chaeditor/panda-primitives';
```
