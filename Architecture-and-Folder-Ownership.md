# Architecture and Folder Ownership

English | [한국어](https://github.com/pcwadarong/chaeditor/wiki/KO-%3A--%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EC%99%80-%ED%8F%B4%EB%8D%94-%EC%B1%85%EC%9E%84)

This page describes the current folder responsibilities in `chaeditor`.

## Top-level package structure

| Path | Responsibility |
| --- | --- |
| `src/core` | public logic-only surface |
| `src/react` | public React component surface |
| `src/default-host` | opt-in default host adapters |
| `src/panda-primitives` | opt-in bundled Panda primitive implementation |
| `src/entities/editor-core` | editor contracts, helpers, and host interfaces |
| `src/features/edit-markdown` | markdown authoring features and helper UI |
| `src/widgets/editor` | assembled editor surface |
| `src/shared` | shared UI, markdown rendering internals, config, and utilities |

## Ownership by area

### `src/core`

Use this area for:

- pure exports
- parser and markdown helpers
- theme contract helpers
- host interface types

This should stay usable without React UI.

### `src/react`

Use this area for:

- public React-facing entrypoints
- editor, toolbar, renderer exports
- primitive registry exports

This is the main package surface most app consumers import from.

### `src/default-host`

Use this area for:

- bundled default upload adapters
- quick-start integration helpers

Treat it as optional and host-facing.
Do not move app-specific API logic here.

### `src/panda-primitives`

Use this area for:

- the bundled Panda-based primitive implementation

This is an implementation surface, not the styling contract itself.

### `src/entities/editor-core`

Use this area for:

- editor data contracts
- markdown transformations
- host adapter interfaces
- theme variable contract

This is the stable logic core behind the public package surface.

### `src/features/edit-markdown`

Use this area for:

- toolbar contracts
- authoring helper features
- image, file, link, math, and video helper UI

This is where interactive authoring behavior lives.

### `src/widgets/editor`

Use this area for:

- the assembled editor shell
- textarea, toolbar, and live preview composition

This is the product-ready composition layer, not the low-level contract layer.

### `src/shared`

Use this area for:

- generic UI primitives
- markdown rendering internals
- shared config and helper utilities

Keep this area reusable and free of editor-specific business naming unless it is a true shared dependency.

## Practical rule

When deciding where a change belongs:

- put pure contracts and helpers in `core` or `entities/editor-core`
- put React integration points in `react`
- put opt-in packaged adapters in `default-host`
- put authoring behavior in `features/edit-markdown`
- put final composition in `widgets/editor`
- put reusable building blocks in `shared`
