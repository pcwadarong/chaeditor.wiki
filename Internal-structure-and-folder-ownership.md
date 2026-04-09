[[내부 구조와 폴더 역할]]

This page describes the current folder structure and ownership boundaries in `chaeditor`.
Use it when you need to decide where a change belongs before editing internal code.

## When to read this

Use this page if:

- you are about to change internal package code and need to choose the right layer first
- a change could fit in `core`, `entities`, `features`, or `shared` and you want a placement rule
- you are reviewing architecture drift or package-surface boundaries

## What you will get from this page

By the end of this page, you should be able to:

- explain what each top-level package area owns
- place a change in the right slice with less guesswork
- distinguish public package surfaces from internal composition layers
- avoid moving product-specific logic into shared or public optional surfaces

## Top-level package structure

| Path                         | Responsibility                                                 |
| ---------------------------- | -------------------------------------------------------------- |
| `src/core`                   | public logic-only surface                                      |
| `src/react`                  | public React component surface                                 |
| `src/default-host`           | optional packaged host helpers                                 |
| `src/panda-primitives`       | optional bundled Panda primitive implementation                |
| `src/entities/editor-core`   | editor contracts, helpers, and host interfaces                 |
| `src/features/edit-markdown` | markdown authoring features and helper UI                      |
| `src/widgets/editor`         | assembled editor surface                                       |
| `src/shared`                 | shared UI, markdown rendering internals, config, and utilities |

## Ownership by area

### `src/core`

Use this area for:

- pure exports
- parser and markdown helpers
- theme contract helpers
- host interface types

This area should stay usable without React UI.

### `src/react`

Use this area for:

- public React-facing entrypoints
- editor, toolbar, and renderer exports
- primitive registry exports

This is the main package surface most applications import from.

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
- theme variable contracts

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

## Placement rule

When deciding where a change belongs:

- put pure contracts and helpers in `core` or `entities/editor-core`
- put React integration points in `react`
- put optional packaged helpers in `default-host`
- put authoring behavior in `features/edit-markdown`
- put final composition in `widgets/editor`
- put reusable building blocks in `shared`

## Common pitfalls

### Moving product-specific policy into `shared`

`shared` should hold generic building blocks, not product-specific business naming or app policy.
If a behavior belongs only to the editor domain, keep it closer to that domain.

### Treating `default-host` as an app integration layer

`default-host` is an optional packaged helper surface.
It should not absorb application-specific API behavior.

### Putting composition logic into low-level contract areas

If a change assembles multiple editor surfaces into a product-ready shell, it usually belongs closer to `widgets/editor` than `core`.

## Related pages

- [[Choosing import paths]]
- [[Integrating chaeditor in Next.js]]
- [[Release Checklist]]
