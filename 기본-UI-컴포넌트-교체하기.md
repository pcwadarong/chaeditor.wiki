[[Replacing default UI primitives]]

이 문서는 theme variable만으로는 부족하고, `chaeditor`가 실제로 렌더링하는 UI shell 자체를 앱 디자인 시스템 컴포넌트로 바꿔야 할 때 보는 가이드입니다.

`primitiveRegistry`로 교체할 수 있는 것은 아래 여섯 가지입니다.

- `Button`
- `Input`
- `Textarea`
- `Popover`
- `Modal`
- `Tooltip`

## 언제 이 문서가 필요한가

아래처럼 앱의 실제 shell을 그대로 쓰고 싶을 때 `primitiveRegistry`를 고려하면 됩니다.

- 제품 디자인 시스템의 button, input, modal, tooltip을 그대로 써야 할 때
- className hook만으로는 맞추기 어려울 때
- 패키지 기본 외형보다 host UI shell과의 일관성이 더 중요할 때

반대로 아래 정도라면 굳이 `primitiveRegistry`까지 갈 필요는 없습니다.

- 색상만 바꿀 때
- 폰트만 바꿀 때
- spacing이나 token만 조정할 때

이 경우는 `createChaeditorThemeVars()`가 더 먼저입니다.

## 가장 작은 시작 예시

처음부터 여섯 개를 다 바꿀 필요는 없습니다.
하나만 먼저 바꿔 보고 패턴을 확인한 뒤 확장하는 편이 안전합니다.

```tsx
import 'chaeditor/styles.css';

import { MarkdownEditor } from 'chaeditor/react';

const HostButton = props => (
  <button {...props} className={`host-button ${props.className ?? ''}`.trim()} />
);

const Example = () => (
  <MarkdownEditor
    contentType="article"
    onChange={() => {}}
    primitiveRegistry={{
      Button: HostButton,
    }}
    value=""
  />
);
```

이 정도만으로도 replacement 흐름이 맞는지 충분히 확인할 수 있습니다.

## 보통은 이런 순서가 안전합니다

추천 순서:

1. 먼저 `createChaeditorThemeVars()`로 token을 맞춘다
2. 그래도 shell 모양이 다르면 `Button`, `Input`, `Textarea`부터 바꾼다
3. 기본 editor 동작이 안정된 뒤에 `Popover`, `Modal`, `Tooltip`을 바꾼다

## primitive별 영향 범위

| Primitive | 주로 영향이 가는 곳 |
| --- | --- |
| `Button` | 툴바 버튼, 모달 액션, picker 액션 |
| `Input` | embed form, URL 입력 |
| `Textarea` | editor 입력 shell |
| `Popover` | 툴바 토큰 picker, 작은 overlay |
| `Modal` | 이미지/비디오 플로우 |
| `Tooltip` | 도움말 affordance, hover hint |

## 자주 생기는 실수

### 너무 일찍 전부 교체하는 경우

이렇게 하면 버그가 패키지 로직인지 host shell 코드인지 분리하기 어려워집니다.
먼저 기본 primitive로 editor가 정상 동작하는지 확인하고, 그 다음 하나씩 바꾸는 편이 좋습니다.

### 패키지 CSS까지 빼버리는 경우

custom shell을 쓰더라도 기본 레이아웃과 token CSS는 여전히 필요할 때가 많습니다.
그 레이어까지 완전히 대체하는 게 아니라면 패키지 CSS는 계속 포함하는 편이 안전합니다.

### popover나 modal shell에서 class hook을 흘리지 않는 경우

이 계열은 위치, 레이아웃, 상태 스타일을 위해 package class hook을 필요로 하는 경우가 많습니다.
host 컴포넌트로 감싸더라도 들어오는 `className`류 props는 그대로 전달하는 편이 좋습니다.

## 템플릿

바로 참고할 수 있는 host preset 템플릿은 아래에 있습니다.

- [recipes/host-presets/README.md](../../recipes/host-presets/README.md)

제공하는 preset은 아래 범위입니다.

- Tailwind CSS
- Emotion
- styled-components
- vanilla-extract

## 함께 보면 좋은 문서

- [CSS 설정 가이드](./css-setup.md)
- [Next.js 통합 가이드](./nextjs-integration.md)
- [패키지 표면과 import 매트릭스](./package-surface-and-import-matrix.md)