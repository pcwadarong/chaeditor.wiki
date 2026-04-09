# chaeditor Wiki

## English

This wiki collects the practical guides you need when you integrate `chaeditor` into a real app.

It covers first setup, host route wiring, CSS setup, replacing default UI primitives, choosing import paths, and pre-release smoke checks.

## Start here

If you are using `chaeditor` for the first time, this order is usually the least confusing:

1. [Integrating chaeditor in Next.js](https://github.com/pcwadarong/chaeditor/wiki/Integrating-chaeditor-in-Next.js)
2. [Styling and CSS setup](https://github.com/pcwadarong/chaeditor/wiki/Styling-and-CSS-setup)
3. [Replacing default UI primitives](https://github.com/pcwadarong/chaeditor/wiki/Replacing-default-UI-primitives)
4. [Choosing import paths](https://github.com/pcwadarong/chaeditor/wiki/Choosing-import-paths)

## Guide map

- [Integrating chaeditor in Next.js](https://github.com/pcwadarong/chaeditor/wiki/Integrating-chaeditor-in-Next.js)  
  Start here if you are wiring `MarkdownEditor`, host adapters, routes, uploads, and preview cards in a Next.js App Router app.

- [Styling and CSS setup](https://github.com/pcwadarong/chaeditor/wiki/Styling-and-CSS-setup)  
  Read this when you need to choose between `styles.css` and `styles-lite.css`, or when math and CSS loading look wrong.

- [Replacing default UI primitives](https://github.com/pcwadarong/chaeditor/wiki/Replacing-default-UI-primitives)  
  Use this when theme variables are not enough and you want to replace buttons, inputs, popovers, modals, or tooltips with your own components.

- [Choosing import paths](https://github.com/pcwadarong/chaeditor/wiki/Choosing-import-paths)  
  Read this when you are not sure whether to import from `chaeditor/react`, `chaeditor/core`, `chaeditor/default-host`, or the CSS entrypoints.

- [Release checklist](https://github.com/pcwadarong/chaeditor/wiki/Release-checklist)  
  Use this before release if the change affects packaging, CSS, fonts, exports, or consumer-side rendering.

- [Internal structure and folder ownership](https://github.com/pcwadarong/chaeditor/wiki/Internal-structure-and-folder-ownership)  
  Read this when you need repository context before changing internal code.

## Related links

- [README](https://github.com/pcwadarong/chaeditor#readme)
- [CONTRIBUTING](https://github.com/pcwadarong/chaeditor/blob/main/CONTRIBUTING.md)
- [Storybook](https://www.chromatic.com/library?appId=69cd38a84da2f3f99e158f5c)
- [npm package](https://www.npmjs.com/package/chaeditor)

---

## 한국어

이 위키는 `chaeditor`를 실제 앱에 붙일 때 필요한 문서를 모아둔 곳입니다.

처음 설치하는 단계부터 host route 연결, CSS 선택, 기본 UI 교체, import 경로 선택, 릴리즈 전 packed tarball 확인까지 실제 작업 순서에 맞춰 정리했습니다.

## 처음 시작한다면

처음 붙일 때는 보통 아래 순서로 보면 가장 덜 헷갈립니다.

1. [Next.js에서 chaeditor 붙이기](https://github.com/pcwadarong/chaeditor/wiki/Next.js에서-chaeditor-붙이기)
2. [스타일 붙이기](https://github.com/pcwadarong/chaeditor/wiki/스타일-붙이기)
3. [기본 UI 컴포넌트 교체하기](https://github.com/pcwadarong/chaeditor/wiki/기본-UI-컴포넌트-교체하기)
4. [무엇을 어디서 import하면 되나](https://github.com/pcwadarong/chaeditor/wiki/무엇을-어디서-import하면-되나)

## 문서 안내

- [Next.js에서 chaeditor 붙이기](https://github.com/pcwadarong/chaeditor/wiki/Next.js에서-chaeditor-붙이기)  
  `MarkdownEditor`, host adapter, route, 업로드, preview card를 Next.js App Router 기준으로 단계별로 설명합니다.

- [스타일 붙이기](https://github.com/pcwadarong/chaeditor/wiki/스타일-붙이기)  
  `styles.css`와 `styles-lite.css` 차이, KaTeX 처리, CSS import 위치, 스타일이 깨질 때 확인할 항목을 설명합니다.

- [기본 UI 컴포넌트 교체하기](https://github.com/pcwadarong/chaeditor/wiki/기본-UI-컴포넌트-교체하기)  
  theme override만으로 부족할 때 `primitiveRegistry`로 버튼, 입력창, 팝오버, 모달, 툴팁을 교체하는 방법을 설명합니다.

- [무엇을 어디서 import하면 되나](https://github.com/pcwadarong/chaeditor/wiki/무엇을-어디서-import하면-되나)  
  `chaeditor/react`, `chaeditor/core`, `chaeditor/default-host`, `styles.css`, `styles-lite.css`를 언제 쓰는지 정리합니다.

- [릴리즈 전 체크리스트](https://github.com/pcwadarong/chaeditor/wiki/릴리즈-전-체크리스트)  
  `build`, `verify:package-surface`, packed tarball smoke test처럼 배포 전에 확인할 항목을 정리합니다.

- [내부 구조와 폴더 역할](https://github.com/pcwadarong/chaeditor/wiki/내부-구조와-폴더-역할)  
  기여자와 유지보수자를 위해 폴더 책임과 레이어 경계를 설명합니다.

## 함께 보면 좋은 곳

- [README](https://github.com/pcwadarong/chaeditor#readme)
- [CONTRIBUTING](https://github.com/pcwadarong/chaeditor/blob/main/CONTRIBUTING.md)
- [스토리북](https://www.chromatic.com/library?appId=69cd38a84da2f3f99e158f5c)
- [npm 패키지](https://www.npmjs.com/package/chaeditor)
