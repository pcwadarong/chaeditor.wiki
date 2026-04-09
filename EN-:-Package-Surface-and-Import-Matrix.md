English | [한국어](./ko/package-surface-and-import-matrix.md)

This page explains what each published entrypoint is for and when to import it.

## Installation model

Install `chaeditor` once.
Do not treat subpaths as separately installed packages.

```bash
npm install react react-dom chaeditor
```

Then import only the entrypoints you need.

## Entry points

| Import path | What it contains | Typical use | Optional |
| --- | --- | --- | --- |
| `chaeditor/react` | React components and registries | editor, renderer, toolbar integration | no |
| `chaeditor/core` | pure helpers and public contracts | markdown utilities, theme vars, server-safe logic | no |
| `chaeditor/default-host` | bundled upload adapter implementations | quick start or demos | yes |
| `chaeditor/panda-primitives` | bundled Panda primitive shells | reuse or wrap package default primitives | yes |
| `chaeditor/styles.css` | bundled styles, theme tokens, KaTeX styles, and KaTeX fonts | safest default styling path | yes |
| `chaeditor/styles-lite.css` | bundled styles and theme tokens without KaTeX runtime styles | lighter styling path when the host owns KaTeX CSS or does not render math | yes |

## Recommended combinations

### Basic editor

- `chaeditor/react`
- `chaeditor/styles.css`

### Renderer only

- `chaeditor/react`
- `chaeditor/styles.css`

### Logic only

- `chaeditor/core`

### Editor with bundled upload adapters

- `chaeditor/react`
- `chaeditor/default-host`
- `chaeditor/styles.css`

### Host design system integration

- `chaeditor/react`
- `chaeditor/core`
- optional `chaeditor/styles.css`
- no need to import `chaeditor/panda-primitives` unless you explicitly want the bundled Panda shells

## Tree-shaking expectation

Selective usage is based on:

- subpath imports
- bundler tree-shaking

It is not based on installing multiple npm packages.

## Import examples

### React surface

```tsx
import { MarkdownEditor, MarkdownRenderer, MarkdownToolbar } from 'chaeditor/react';
```

### Core helpers

```ts
import { createChaeditorThemeVars, parseRichMarkdownSegments } from 'chaeditor/core';
```

### Default host adapters

```ts
import { uploadEditorFile, uploadEditorImage, uploadEditorVideo } from 'chaeditor/default-host';
```

### Panda primitives

```ts
import { Button, createPandaMarkdownPrimitiveRegistry } from 'chaeditor/panda-primitives';
```
