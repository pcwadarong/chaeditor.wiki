English | [한국어](./ko/nextjs-integration.md)

This guide explains how to use `chaeditor` in a Next.js App Router project.

## Support summary

- `chaeditor` supports Next.js as a React package.
- There is no separate Next-specific package.
- You install `chaeditor` once and consume the same published subpaths:
  - `chaeditor/react`
  - `chaeditor/core`
  - `chaeditor/default-host`
  - `chaeditor/panda-primitives`
  - `chaeditor/styles.css`

## Server and client boundaries

Use the package with the following rule:

| Surface | Next.js usage |
| --- | --- |
| `MarkdownRenderer` | server-friendly |
| `MarkdownEditor` | client component |
| `MarkdownToolbar` | client component |
| `chaeditor/core` | safe for shared logic and server-side helpers |
| embed helpers, modals, popovers | client component |

In practice:

- render markdown on the server when possible
- keep authoring UI inside a client boundary
- keep upload, href resolution, and preview metadata in your own app layer

## Basic App Router setup

### 1. Import the default package styles

Import the bundled styles once from your root layout or another global entry.

```tsx
import 'chaeditor/styles.css';
```

### 2. Use `MarkdownRenderer` in a server component

```tsx
import { MarkdownRenderer } from 'chaeditor/react';

type Props = {
  markdown: string;
};

const ArticleBody = async ({ markdown }: Props) => {
  return <MarkdownRenderer markdown={markdown} />;
};

export default ArticleBody;
```

### 3. Use `MarkdownEditor` in a client component

```tsx
'use client';

import { useState } from 'react';

import { MarkdownEditor } from 'chaeditor/react';

const EditorClient = () => {
  const [value, setValue] = useState('');

  return <MarkdownEditor contentType="article" onChange={setValue} value={value} />;
};

export default EditorClient;
```

## Host adapter ownership

`chaeditor` is intentionally opinionated about where host-specific behavior should live.

Keep these outside the package:

- file uploads
- video uploads
- image uploads
- href resolution
- link preview metadata
- product-specific image rendering

This keeps the editor package reusable across different storage, API, and routing stacks.

## Common integration pattern

Recommended shape in a Next.js app:

1. server route or server action handles upload and persistence
2. the client editor calls host adapters
3. the renderer uses host adapters only for rendering or metadata lookup

## Notes

- If you already have a design system, use `primitiveRegistry` instead of reusing the bundled Panda primitive shells.
- If you only need the markdown renderer on the server, you can use `chaeditor/react` plus `chaeditor/styles.css` without adopting the editor surface.
