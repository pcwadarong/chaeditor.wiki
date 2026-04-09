KO [[무엇을 어디서 import하면 되나]]

This page explains what each published entrypoint provides and when to import it.
Read it when you need a package-level map before choosing a framework-specific guide.

## When to read this

Use this page if:

- you are deciding which published subpaths your app actually needs
- you need to explain the package surface to another engineer before implementation starts
- you want to confirm whether a helper belongs to `react`, `core`, `default-host`, or a CSS entrypoint

## What you will get from this page

By the end of this page, you should be able to:

- pick the correct runtime entrypoint for editor, renderer, or logic-only usage
- choose between `styles.css` and `styles-lite.css`
- understand which subpaths are optional rather than required
- avoid root-import examples when a more specific subpath is available

## Installation model

Install `chaeditor` once.
Do not treat subpaths as separately installed packages.

```bash
npm install react react-dom chaeditor
```

After installation, import only the entrypoints your app needs.
For application code, prefer `chaeditor/react` and `chaeditor/core` over the root `chaeditor` entrypoint.

## Entry points

| Import path                  | What it contains                                                                       | Typical use                                                               | Optional |
| ---------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | -------- |
| `chaeditor/react`            | React components and registries                                                        | editor, renderer, toolbar integration                                     | no       |
| `chaeditor/core`             | pure helpers and public contracts                                                      | markdown utilities, theme vars, server-safe logic                         | no       |
| `chaeditor/default-host`     | bundled upload adapters and host-adapter helpers such as `createDefaultHostAdapters()` | quick start, demos, or route-convention wiring                            | yes      |
| `chaeditor/panda-primitives` | bundled Panda primitive shells                                                         | reuse or wrap package defaults                                            | yes      |
| `chaeditor/styles.css`       | bundled styles, theme tokens, KaTeX styles, and KaTeX fonts                            | safest default styling path                                               | yes      |
| `chaeditor/styles-lite.css`  | bundled styles and theme tokens without KaTeX runtime styles                           | lighter styling path when the host owns KaTeX CSS or does not render math | yes      |

## Recommended combinations

### Basic editor

- `chaeditor/react`
- `chaeditor/styles.css`

### Basic editor with lighter CSS

- `chaeditor/react`
- `chaeditor/styles-lite.css`
- `katex/dist/katex.min.css` when math is rendered

### Renderer only

- `chaeditor/react`
- `chaeditor/styles.css`

### Logic only

- `chaeditor/core`

### Editor with bundled host helpers

- `chaeditor/react`
- `chaeditor/default-host`
- `chaeditor/styles.css`

### Host design system integration

- `chaeditor/react`
- `chaeditor/core`
- optional `chaeditor/styles.css`
- optional `chaeditor/panda-primitives` only when you want the bundled Panda shells

## CSS entrypoints

### `chaeditor/styles.css`

Use this when:

- you want the package defaults to work without extra setup
- you render math
- you do not want to manage KaTeX CSS and fonts separately

### `chaeditor/styles-lite.css`

Use this when:

- your app does not render math
- your app already imports `katex/dist/katex.min.css`
- you intentionally want the lighter CSS bundle

If you use `chaeditor/styles-lite.css` and render math, also import:

```tsx
import "katex/dist/katex.min.css";
```

## Tree-shaking expectation

Selective usage is based on:

- subpath imports
- bundler tree-shaking

It is not based on installing multiple npm packages.
The root `chaeditor` import is kept for compatibility, but it is not the path to recommend in examples or application code.

## Import examples

### React surface

```tsx
import {
  MarkdownEditor,
  MarkdownRenderer,
  MarkdownToolbar,
} from "chaeditor/react";
```

### Core helpers

```ts
import {
  createChaeditorThemeVars,
  parseRichMarkdownSegments,
} from "chaeditor/core";
```

### Default host helpers

```ts
import { createDefaultHostAdapters } from "chaeditor/default-host";

const adapters = createDefaultHostAdapters();
```

### Panda primitives

```ts
import {
  Button,
  createPandaMarkdownPrimitiveRegistry,
} from "chaeditor/panda-primitives";
```

## Common pitfalls

### Treating subpaths as separately installed packages

Subpaths are import paths, not distinct npm packages.
Install `chaeditor` once and choose the correct import path in code.

### Starting from the root `chaeditor` import in examples

The root entrypoint remains available for compatibility, but it is not the clearest entry for new integrations.
Prefer subpaths in documentation and application code.

### Choosing `styles-lite.css` without owning KaTeX CSS

If you render math with `styles-lite.css`, the host must import `katex/dist/katex.min.css` separately.
Without that import, math output will render structurally but not look correct.

## Related pages

- [[Styling and CSS setup]]
- [[Integrating chaeditor in Next.js]]
- [[Host Adapters Reference]]
- [[Release Checklist]]
