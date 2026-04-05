[English](https://github.com/pcwadarong/chaeditor/wiki/EN-%3A-Architecture-and-Folder-Ownership) | 한국어

이 문서는 `chaeditor`의 현재 폴더 구조와 각 영역의 책임을 설명합니다.

## 최상위 패키지 구조

| 경로 | 책임 |
| --- | --- |
| `src/core` | 로직 전용 공개 surface |
| `src/react` | React 컴포넌트 공개 surface |
| `src/default-host` | opt-in 기본 host adapter |
| `src/panda-primitives` | opt-in Panda primitive 구현 |
| `src/entities/editor-core` | editor 계약, helper, host interface |
| `src/features/edit-markdown` | markdown 작성 기능과 helper UI |
| `src/widgets/editor` | 조립된 editor surface |
| `src/shared` | 공용 UI, markdown rendering 내부 구현, config, 유틸 |

## 영역별 책임

### `src/core`

여기에는 아래가 들어갑니다.

- 순수 export
- parser와 markdown helper
- theme contract helper
- host interface type

React UI 없이도 사용할 수 있어야 합니다.

### `src/react`

여기에는 아래가 들어갑니다.

- React 공개 entrypoint
- editor, toolbar, renderer export
- primitive registry export

대부분의 앱 통합은 이 surface를 통해 이루어집니다.

### `src/default-host`

여기에는 아래가 들어갑니다.

- 번들된 기본 upload adapter
- 빠른 시작용 integration helper

opt-in host surface로 취급해야 하며, 제품별 API 로직을 여기로 끌어오면 안 됩니다.

### `src/panda-primitives`

여기에는 아래가 들어갑니다.

- 번들된 Panda 기반 primitive 구현

이건 스타일 계약 자체가 아니라 기본 구현 surface입니다.

### `src/entities/editor-core`

여기에는 아래가 들어갑니다.

- editor 데이터 계약
- markdown transform
- host adapter interface
- theme variable contract

공개 패키지 표면 아래에서 동작하는 안정적인 로직 코어입니다.

### `src/features/edit-markdown`

여기에는 아래가 들어갑니다.

- toolbar contract
- 작성 보조 기능
- image, file, link, math, video helper UI

즉 인터랙티브한 authoring behavior가 사는 곳입니다.

### `src/widgets/editor`

여기에는 아래가 들어갑니다.

- 조립된 editor shell
- textarea, toolbar, live preview 조합

낮은 수준 계약이 아니라, 실제 제품형 composition layer입니다.

### `src/shared`

여기에는 아래가 들어갑니다.

- 공용 UI primitive
- markdown rendering 내부 구현
- 공용 config와 유틸

재사용 가능한 영역으로 유지해야 하며, 진짜 공용 의존이 아닌 editor 전용 business naming은 되도록 넣지 않습니다.

## 실무 기준

어디에 둘지 애매할 때는 이렇게 판단하면 됩니다.

- 순수 계약과 helper는 `core` 또는 `entities/editor-core`
- React 통합 표면은 `react`
- opt-in packaged adapter는 `default-host`
- 작성 기능은 `features/edit-markdown`
- 최종 조합은 `widgets/editor`
- 재사용 가능한 building block은 `shared`
