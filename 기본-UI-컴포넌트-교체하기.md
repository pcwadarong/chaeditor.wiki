[[Replacing default UI primitives]]

이 문서는 theme variable 조정만으로는 부족하고, `chaeditor`가 실제로 렌더링하는 UI shell을 앱 디자인 시스템 컴포넌트로 교체해야 할 때 참고하는 가이드입니다.
`primitiveRegistry`를 사용해 host 소유 UI primitive를 editor surface에 연결하는 방법을 중심으로 설명합니다.

`primitiveRegistry`로 교체할 수 있는 것은 아래 여섯 가지입니다.

- `Button`
- `Input`
- `Textarea`
- `Popover`
- `Modal`
- `Tooltip`

## 언제 이 문서가 필요한가

아래와 같이 앱의 실제 shell을 그대로 사용해야 할 때 `primitiveRegistry`를 검토하면 됩니다.

- 제품 디자인 시스템의 button, input, modal, tooltip을 그대로 써야 할 때
- className hook만으로는 맞추기 어려울 때
- 패키지 기본 외형보다 host UI shell과의 일관성이 더 중요할 때

반대로 아래 범위라면 `primitiveRegistry`까지 사용할 필요는 없습니다.

- 색상만 바꿀 때
- 폰트만 바꿀 때
- spacing이나 token만 조정할 때

이 경우에는 `createChaeditorThemeVars()`를 먼저 적용하는 편이 적절합니다.

## 가장 작은 시작 예시

처음부터 여섯 가지 primitive를 모두 교체할 필요는 없습니다.
하나의 shell부터 교체해 패턴을 확인한 뒤 범위를 넓히는 방식을 권장합니다.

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

이 예시만으로도 replacement 흐름이 적절한지 충분히 검증할 수 있습니다.

## 권장 적용 순서

권장 순서:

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

이 경우 버그가 패키지 로직에서 비롯된 것인지, host shell 코드에서 비롯된 것인지 구분하기 어려워집니다.
먼저 기본 primitive로 editor가 정상 동작하는지 확인한 뒤, shell을 하나씩 교체하는 편이 안전합니다.

### 패키지 CSS까지 빼버리는 경우

custom shell을 사용하더라도 기본 레이아웃과 token CSS는 계속 필요한 경우가 많습니다.
해당 레이어까지 전부 대체하지 않는다면 패키지 CSS를 계속 포함하는 구성을 권장합니다.

### popover나 modal shell에서 class hook을 흘리지 않는 경우

이 계열은 위치, 레이아웃, 상태 스타일을 위해 package class hook에 의존하는 경우가 많습니다.
host 컴포넌트로 감싸더라도 전달받은 `className` 계열 props는 그대로 전달하는 구성이 바람직합니다.

## 템플릿

바로 적용할 수 있는 host preset 템플릿은 아래에서 확인할 수 있습니다.

- [recipes/host-presets/README.md](../../recipes/host-presets/README.md)

제공하는 preset은 아래와 같습니다.

- Tailwind CSS
- Emotion
- styled-components
- vanilla-extract

## 함께 보면 좋은 문서

- [CSS 설정 가이드](./css-setup.md)
- [Next.js 통합 가이드](./nextjs-integration.md)
- [패키지 표면과 import 매트릭스](./package-surface-and-import-matrix.md)