EN [[Complex surfaces and host ownership]]

이 문서는 패키지 기본 UI가 어느 정도 완성된 표면으로 느껴질 때, 그것을 그대로 둘지, 확장할지, host 앱이 직접 소유할지를 판단하기 위한 가이드입니다.
단일 primitive 교체보다 범위가 큰 surface를 중심으로 설명합니다.

## 언제 이 문서를 읽어야 하나

아래 상황이라면 이 문서를 보면 좋습니다.

- 기본 gallery, image viewer, code block이 충분히 가깝지만 완전히 맞지는 않는 경우
- 패키지 UI를 유지할지, host 소유로 옮길지 팀 기준을 정해야 하는 경우
- 변경이 routing, analytics, gesture, media action, 제품별 상호작용 규칙과 연결되는 경우

## 이 문서를 읽으면 얻을 수 있는 것

이 문서를 읽고 나면 아래를 판단할 수 있습니다.

- 복잡한 surface를 당분간 패키지 소유로 유지해도 되는지
- 언제 host 소유가 정당화되는지
- 시각적 차이와 행동/통합 차이를 구분하는 기준
- 큰 surface를 교체할 때도 놓치면 안 되는 접근성 관점

## Gallery slider와 image viewer modal

### 패키지 기본 구현을 유지해도 되는 경우

- markdown 이미지와 gallery block을 바로 동작하게 하고 싶을 때
- 기본 zoom, thumbnail, 이전/다음 이동이 제품 요구와 크게 다르지 않을 때
- 아직 routing 연동 deep link나 제품 브랜드 lightbox shell이 필요하지 않을 때

### host 소유를 검토해야 하는 경우

- viewer가 앱의 modal, analytics, routing, gesture system과 통합되어야 할 때
- action bar에 download, annotate, share, asset handoff 같은 제품별 액션이 필요할 때
- thumbnail rail, fullscreen shell, media permission 정책을 다르게 가져가야 할 때

### 구현 메모

- 기본 gallery slider와 image viewer 동작은 패키지가 소유합니다
- 이미지 렌더링 자체는 host adapter로 이미 일부 조정할 수 있습니다
- 전체 viewer를 교체한다면 keyboard navigation, focus containment, zoom control, 설명용 label 같은 접근성 계약도 같이 가져가야 합니다

## Renderer code block

### 패키지 기본 구현을 유지해도 되는 경우

- 언어 라벨이 있는 읽기 좋은 fenced code block이면 충분할 때
- 문서나 콘텐츠 surface에 실행형 snippet이나 제품별 annotation이 아직 필요하지 않을 때
- 다른 플랫폼과 완전히 동일한 syntax highlighting이 필수는 아닐 때

### host 소유를 검토해야 하는 경우

- 디자인 시스템 기준의 code frame, toolbar, copy button, annotation 모델이 따로 있을 때
- line emphasis, runnable example, tab, file group, interactive playground가 필요할 때
- 이미 문서 플랫폼 전반에 더 강한 code presentation 기준이 있을 때

### 구현 메모

- code block은 markdown renderer 파이프라인의 일부이지, 별도 public component는 아닙니다
- 교체는 보통 leaf component 하나를 바꾸는 수준이 아니라 renderer override나 renderer 구조 결정과 연결됩니다

## 판단 기준

먼저 아래 질문을 보면 정리가 쉽습니다.

1. 패키지 기본 구현이 제품성과 접근성 기준에서 이미 충분한가
2. 차이가 단지 시각적인가, 아니면 routing, analytics, 권한, 상호작용 패턴까지 바꾸는가
3. 현재 계약을 확장하면 되는가, 아니면 surface 전체를 host가 가져가야 하는가

차이가 대부분 시각적이라면 패키지 기본 구현을 더 오래 유지해도 됩니다.
반대로 제품 동작이나 통합 경계가 달라진다면 host 소유가 더 자연스러워집니다.

## 자주 막히는 지점

### 스타일 차이만으로 큰 surface를 전부 교체하는 경우

차이가 주로 시각적이라면 theme variable, primitive 교체, 이미지 adapter 정도로 충분할 수 있습니다.
행동 경계가 바뀌는 경우에만 전체 host 소유를 검토하는 편이 좋습니다.

### viewer를 교체하면서 접근성 계약을 놓치는 경우

이미지 viewer와 gallery slider는 keyboard, focus, label 계약을 함께 갖고 있습니다.
shell이 바뀌더라도 그 책임은 그대로 따라옵니다.

### code block을 독립 컴포넌트처럼 보는 경우

code block은 markdown renderer 파이프라인 안에 있습니다.
큰 변경은 leaf swap보다 renderer 수준 결정이 더 중요합니다.

## 함께 보면 좋은 문서

- [[Host Adapter 레퍼런스]]
- [[기본 UI 컴포넌트 교체하기]]
- [[Next.js에서 chaeditor 붙이기]]
