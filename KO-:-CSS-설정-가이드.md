[English](../css-setup.md) | 한국어

이 문서는 `chaeditor/styles.css`와 `chaeditor/styles-lite.css` 중 무엇을 골라야 하는지, 어디서 import해야 하는지, 실제 소비자 앱에서 스타일이 깨질 때 무엇을 먼저 확인해야 하는지 정리합니다.

## 먼저 결정할 것

아래 둘 중 하나를 고르면 됩니다.

| 경로 | 이런 경우에 사용 | 포함 내용 |
| --- | --- | --- |
| `chaeditor/styles.css` | 가장 안전한 기본값이 필요할 때, 또는 math를 렌더링할 때 | 패키지 스타일, Panda 산출물, KaTeX 스타일, KaTeX 폰트 |
| `chaeditor/styles-lite.css` | KaTeX 스타일을 앱이 직접 관리할 때, 또는 math를 안 쓸 때 | KaTeX 런타임 스타일이 빠진 패키지 스타일 |

가장 안전한 기본 선택:

```tsx
import 'chaeditor/styles.css';
```

더 가벼운 선택:

```tsx
import 'chaeditor/styles-lite.css';
```

`styles-lite.css`를 쓰면서 math를 렌더링한다면 아래 import가 추가로 필요합니다.

```tsx
import 'chaeditor/styles-lite.css';
import 'katex/dist/katex.min.css';
```

## CSS는 어디서 import하나

패키지 CSS는 앱의 전역 진입점에서 한 번만 import하는 편이 가장 안전합니다.

보통은 아래 위치 중 하나입니다.

- Next.js App Router: `app/layout.tsx`
- Vite 또는 CRA: `src/main.tsx`
- Storybook이나 docs shell: preview 루트 파일

앱이 의도적으로 route 단위 CSS 분리를 하지 않는다면, 기능 파일마다 따로 import하는 방식은 피하는 편이 좋습니다.

## `styles.css`를 쓰면 좋은 경우

- 패키지 기본 동작을 가장 단순하게 가져가고 싶을 때
- math를 렌더링할 때
- KaTeX 스타일과 폰트를 따로 관리하고 싶지 않을 때
- 실제 소비자 앱 디버깅에서 가장 단순한 기준점을 먼저 보고 싶을 때

## `styles-lite.css`를 쓰면 좋은 경우

- 앱이 이미 `katex/dist/katex.min.css`를 import하고 있을 때
- 앱에서 math를 렌더링하지 않을 때
- 패키지 CSS 번들을 조금 더 작게 가져가고 싶을 때
- KaTeX 스타일도 앱 디자인 시스템 소유 범위로 보고 있을 때

## 자주 막히는 경우

### math는 렌더링되는데 모양이 깨질 때

대부분 아래 중 하나입니다.

- `styles-lite.css`만 import하고 `katex/dist/katex.min.css`를 빠뜨림
- KaTeX CSS는 들어왔는데 실제 빌드 결과에 KaTeX 폰트 파일이 포함되지 않음
- 앱에서 패키지 CSS를 조건부로 import해서 렌더러가 먼저 뜸

### Storybook에서는 괜찮은데 실제 소비자 앱에서만 모양이 다를 때

이럴 때는 source import만 보지 말고 packed package 기준으로 확인하는 편이 좋습니다.
가장 안전한 흐름은 아래입니다.

```bash
pnpm run build
pnpm run verify:package-surface
pnpm pack --pack-destination .tmp
```

그 다음 임시 소비자 앱에 tarball을 설치해서 봅니다.

## 빠른 consumer smoke test

배포 전에 한 번 더 확실히 보고 싶다면 아래 흐름을 추천합니다.

```bash
pnpm run build
pnpm run verify:package-surface
pnpm pack --pack-destination .tmp

mkdir -p ../chaeditor-consumer-smoke
cd ../chaeditor-consumer-smoke
pnpm create vite . --template react-ts
pnpm add file:../chaeditor/.tmp/chaeditor-0.1.0.tgz
```

그 다음 실제 소비자 앱처럼 import 합니다.

```tsx
import 'chaeditor/styles.css';
import { MarkdownRenderer } from 'chaeditor/react';
```

이 방식은 아래 문제를 잡는 데 특히 유용합니다.

- packed asset 누락
- CSS 산출물 깨짐
- KaTeX 회귀
- 폰트 회귀
- pack 이후에만 드러나는 export-map 문제

## 함께 보면 좋은 문서

- [패키지 표면과 import 매트릭스](./package-surface-and-import-matrix.md)
- [Next.js 통합 가이드](./nextjs-integration.md)
- [릴리즈 체크리스트](./release-checklist.md)
