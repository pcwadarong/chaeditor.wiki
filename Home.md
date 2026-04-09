# chaeditor Wiki

## English

This wiki collects the practical developer documentation for integrating `chaeditor` into a real application.
It focuses on setup order, package boundaries, host responsibilities, and release checks rather than UI showcase material.

## Start here

If you are using `chaeditor` for the first time, this is the most practical reading order:

1. [[Integrating chaeditor in Next.js]]
2. [[Styling and CSS setup]]
3. [[Choosing import paths]]
4. [[Host Adapters Reference]]
5. [[Replacing default UI primitives]]

## Guide map

- [[Integrating chaeditor in Next.js]]
  Step-by-step integration guide for `MarkdownEditor`, `MarkdownRenderer`, host adapters, uploads, and preview routes in a Next.js App Router app.

- [[Styling and CSS setup]]
  Explains how to choose between `styles.css` and `styles-lite.css`, where to import package CSS, and how to debug math or packaged-style regressions.

- [[Choosing import paths]]
  Maps the published subpaths, clarifies which ones are optional, and shows which entrypoint to import for editor, renderer, core helpers, or host helpers.

- [[Host Adapters Reference]]
  TypeScript-first contract reference for `uploadImage`, `uploadFile`, `uploadVideo`, `fetchLinkPreviewMeta`, `resolveAttachmentHref`, `renderImage`, and `imageViewerLabels`.

- [[Replacing default UI primitives]]
  Explains when to keep the package primitives, when to use `primitiveRegistry`, and how to replace package shells with host-owned UI components.

- [[Complex surfaces and host ownership]]
  Helps you decide whether larger surfaces such as the gallery slider, image viewer, and renderer code blocks should stay package-owned or move into host ownership.

- [[Release Checklist]]
  Release-sensitive checklist for packaging, exports, CSS, fonts, and consumer-facing smoke tests.

- [[Internal structure and folder ownership]]
  Architecture guide for contributors who need to place changes in the correct internal layer.

## How to use this wiki

- Use Storybook when you want to inspect UI behavior and surface-level examples.
- Use this wiki when you need implementation guidance, package contracts, or release procedures.
- Start with setup guides first, then move to reference pages only when the integration reaches that boundary.

## Related links

- [README](https://github.com/pcwadarong/chaeditor#readme)
- [CONTRIBUTING](https://github.com/pcwadarong/chaeditor/blob/main/CONTRIBUTING.md)
- [Storybook](https://www.chromatic.com/library?appId=69cd38a84da2f3f99e158f5c)
- [npm package](https://www.npmjs.com/package/chaeditor)

---

## 한국어

이 위키는 `chaeditor`를 실제 애플리케이션에 통합할 때 필요한 개발자 문서를 모아 둔 공간입니다.
UI 소개보다 설정 순서, package 경계, host 책임, 릴리즈 전 점검 절차를 중심으로 정리했습니다.

## 처음 시작한다면

처음 통합할 때는 아래 순서로 읽는 편이 가장 실용적입니다.

1. [[Next.js에서 chaeditor 붙이기]]
2. [[스타일 붙이기]]
3. [[무엇을 어디서 import하면 되나]]
4. [[Host Adapter 레퍼런스]]
5. [[기본 UI 컴포넌트 교체하기]]

## 문서 안내

- [[Next.js에서 chaeditor 붙이기]]
  `MarkdownEditor`, `MarkdownRenderer`, host adapter, 업로드 route, preview route를 Next.js App Router 기준으로 단계별로 설명합니다.

- [[스타일 붙이기]]
  `styles.css`와 `styles-lite.css` 선택 기준, package CSS import 위치, math와 packaged style 회귀 점검 방법을 정리합니다.

- [[무엇을 어디서 import하면 되나]]
  publish된 subpath를 한눈에 정리하고, editor, renderer, core helper, host helper에 어떤 entrypoint를 써야 하는지 설명합니다.

- [[Host Adapter 레퍼런스]]
  `uploadImage`, `uploadFile`, `uploadVideo`, `fetchLinkPreviewMeta`, `resolveAttachmentHref`, `renderImage`, `imageViewerLabels`의 정확한 계약을 정리한 TypeScript 기준 레퍼런스입니다.

- [[기본 UI 컴포넌트 교체하기]]
  package 기본 primitive를 유지할지, `primitiveRegistry`를 써서 host UI shell로 교체할지 판단하는 기준과 적용 순서를 설명합니다.

- [[복잡한 표면과 host 소유권 판단하기]]
  gallery slider, image viewer, renderer code block처럼 범위가 큰 surface를 패키지 소유로 둘지, host 소유로 옮길지 판단하는 데 도움을 줍니다.

- [[릴리즈 전 체크리스트]]
  packaging, exports, CSS, 폰트, 소비자 smoke test를 포함한 릴리즈 민감 변경용 점검 절차입니다.

- [[내부 구조와 폴더 역할]]
  내부 기여 시 변경을 어느 레이어에 배치해야 하는지 판단하기 위한 아키텍처 문서입니다.

## 이 위키를 사용하는 방식

- UI 동작과 예시는 Storybook에서 확인합니다.
- 구현 가이드, package 계약, 릴리즈 절차는 이 위키를 기준으로 봅니다.
- 처음에는 설정 문서부터 읽고, 통합이 진행된 뒤 필요한 시점에만 레퍼런스 문서로 넘어가면 됩니다.

## 함께 보면 좋은 곳

- [README](https://github.com/pcwadarong/chaeditor/blob/main/README.ko.md)
- [CONTRIBUTING](https://github.com/pcwadarong/chaeditor/blob/main/CONTRIBUTING.ko.md)
- [스토리북](https://www.chromatic.com/library?appId=69cd38a84da2f3f99e158f5c)
- [npm 패키지](https://www.npmjs.com/package/chaeditor)
