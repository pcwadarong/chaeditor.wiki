> 이 문서는 패키지 기본 UI가 꽤 커 보이기 시작해서, 그대로 둘지, 조금 확장할지, 아니면 host 앱이 직접 가져갈지를 판단해야 할 때 봅니다.

## 이미지 갤러리 슬라이더와 이미지 뷰어 모달

### 패키지 기본 UI를 유지해도 되는 경우

- markdown 이미지와 gallery 블록을 바로 쓰고 싶다.
- 기본 zoom, thumbnail, 이전-다음 탐색이 이미 제품 요구에 꽤 가깝다.
- 라우팅과 연결된 deep link나 강한 브랜딩이 들어간 라이트박스가 아직 필요하지 않다.

### host 소유를 고려해야 하는 경우

- 뷰어가 앱의 모달, analytics, 라우팅, gesture 시스템과 강하게 연결되어야 한다.
- action bar에 다운로드, 공유, 주석, 에셋 라이브러리 연결 같은 제품 전용 동작이 들어가야 한다.
- thumbnail rail, fullscreen shell, media 권한 모델을 아예 다른 방식으로 가져가야 한다.

### 구현 메모

- 현재 기본 gallery slider와 image viewer 동작은 패키지가 맡는다.
- 이미지 렌더링 일부는 host adapter로 이미 영향 줄 수 있다.
- 전체 viewer를 교체할 때는 키보드 탐색, focus containment, zoom controls, label 같은 접근성 계약을 같이 챙겨야 한다.

## 렌더러 코드 블록

### 패키지 기본 UI를 유지해도 되는 경우

- 언어 라벨이 붙은 읽기 좋은 fenced code block이면 충분하다.
- 실행 가능한 예제나 제품 전용 annotation이 아직 필요하지 않다.
- 다른 문서 플랫폼과 syntax theme를 완전히 맞출 필요가 없다.

### host 소유를 고려해야 하는 경우

- 디자인 시스템 기준으로 다른 code frame, toolbar, copy button, annotation 모델이 필요하다.
- line emphasis, runnable example, 탭, 파일 그룹, playground 같은 기능이 필요하다.
- 기존 문서 플랫폼이 이미 더 강한 코드 표현 규칙을 가지고 있다.

### 구현 메모

- 코드 블록은 markdown renderer pipeline의 일부이지, 따로 마운트하는 공개 컴포넌트 하나가 아니다.
- 그래서 교체는 leaf component 하나를 바꾸는 작업보다는 renderer override나 renderer 구조 변경에 가깝다.

## 어떻게 판단하면 좋은가

먼저 이 질문부터 보면 된다.

1. 지금 패키지 기본 UI가 제품 관점과 접근성 관점에서 이미 충분한가?
2. 차이가 시각적인 수준인가, 아니면 라우팅, analytics, 권한, 상호작용까지 바뀌는가?
3. host가 현재 계약을 조금 확장하면 되는가, 아니면 표면 전체를 직접 가져가야 하는가?

대부분 시각 차이만 있다면 패키지 기본 UI를 더 오래 유지하는 쪽이 낫다.
제품 동작과 통합 경계가 바뀐다면 host 소유를 더 진지하게 고려하는 게 맞다.
