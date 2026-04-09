KO [[Next.js에서 chaeditor 붙이기]]

This guide is for people integrating `chaeditor` into a Next.js App Router project for the first time.
It is written as a practical walkthrough so you can create the right files, wire the right routes, and know what to verify before release.

## When to read this

Use this guide if:

- you are integrating `MarkdownEditor` or `MarkdownRenderer` into a Next.js App Router app for the first time
- you want to know exactly which files to create
- uploads and preview fetching still feel ambiguous
- you want a setup order, not only a contract reference

## What you will get from this page

By the end of this guide, you should have all of the following working:

- `MarkdownRenderer` rendering safely on the server
- `MarkdownEditor` running in a client component
- image, attachment, and video upload routes wired into the editor
- OG or link preview cards showing up when users paste links
- a clear checklist for what to verify before shipping

## Support summary

- `chaeditor` supports Next.js as a React package
- there is no separate Next-specific package
- you install `chaeditor` once and consume the same published subpaths:
  - `chaeditor/react`
  - `chaeditor/core`
  - `chaeditor/default-host`
  - `chaeditor/panda-primitives`
  - `chaeditor/styles.css`

## Server and client boundaries

Use the package with the following rule:

| Surface                             | Next.js usage                                 |
| ----------------------------------- | --------------------------------------------- |
| `MarkdownRenderer`                  | server-friendly                               |
| `MarkdownEditor`                    | client component                              |
| `MarkdownToolbar`                   | client component                              |
| `chaeditor/core`                    | safe for shared logic and server-side helpers |
| embed helpers, modals, and popovers | client component                              |

In practice:

- render markdown on the server when possible
- keep authoring UI inside a client boundary
- keep upload, href resolution, and preview metadata in your own app layer

## Shortest recommended path

The least confusing setup order is:

1. import the global CSS entry first
2. mount `MarkdownRenderer` and `MarkdownEditor` once each
3. confirm typing and basic UI before adding adapters
4. add `createDefaultHostAdapters()` only after the editor surface is already mounted
5. create the expected route files
6. test image upload, file attachment, and link paste once each

## Basic App Router setup

### 1. Import the default package styles

Import the bundled styles once from your root layout or another global entry:

```tsx
import "chaeditor/styles.css";
```

### 2. Use `MarkdownRenderer` in a server component

```tsx
import { MarkdownRenderer } from "chaeditor/react";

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
"use client";

import { useState } from "react";

import { MarkdownEditor } from "chaeditor/react";

const EditorClient = () => {
  const [value, setValue] = useState("");

  return (
    <MarkdownEditor contentType="article" onChange={setValue} value={value} />
  );
};

export default EditorClient;
```

## Host adapter ownership

`chaeditor` intentionally separates package-owned UI from host-owned application behavior.
The host app should own:

- file uploads
- video uploads
- image uploads
- href resolution
- link preview metadata
- product-specific image rendering

This keeps the package reusable across different storage, API, and routing stacks.

## Recommended file layout

If you start with `createDefaultHostAdapters()`, this is a practical baseline:

```text
app/
  layout.tsx
  article/
    page.tsx
    EditorClient.tsx
  api/
    attachments/
      route.ts
    images/
      route.ts
    videos/
      route.ts
    link-preview/
      route.ts
```

## `createDefaultHostAdapters()` route convention

Use `chaeditor/default-host` when you want the shortest path to a working host adapter setup.

```tsx
"use client";

import { useState } from "react";

import { createDefaultHostAdapters } from "chaeditor/default-host";
import { MarkdownEditor } from "chaeditor/react";

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState("");

  return (
    <MarkdownEditor
      adapters={adapters}
      contentType="article"
      onChange={setValue}
      value={value}
    />
  );
};

export default EditorClient;
```

This helper expects the following files:

- `app/api/attachments/route.ts`
- `app/api/images/route.ts`
- `app/api/videos/route.ts`
- `app/api/link-preview/route.ts`

Typical request and response shapes:

| File                            | Method | Request                                                       | Response JSON                                           |
| ------------------------------- | ------ | ------------------------------------------------------------- | ------------------------------------------------------- |
| `app/api/attachments/route.ts`  | `POST` | `multipart/form-data` with `file`, `contentType`              | `{ url, fileName, fileSize, contentType }`              |
| `app/api/images/route.ts`       | `POST` | `multipart/form-data` with `file`, `contentType`, `imageKind` | `{ url }`                                               |
| `app/api/videos/route.ts`       | `POST` | `multipart/form-data` with `file`, `contentType`              | `{ url }`                                               |
| `app/api/link-preview/route.ts` | `GET`  | `?url=...`                                                    | `{ title, description, siteName, image, favicon, url }` |

If your app already has different route names, define adapters directly instead of forcing your API shape into the helper convention.

## Common pitfalls

### Starting with adapters before mounting the editor once

This makes it harder to separate package wiring issues from host API issues.
Mount the editor and renderer first, then add adapters.

### Treating `createDefaultHostAdapters()` as required

It is a helper, not the package contract itself.
If your app already has stable API routes, direct adapter wiring may be clearer.

### Keeping upload policy inside the package layer

Storage destination, auth, CDN policy, and persistence all belong to the host app.
The package should receive final URLs and preview metadata, not host-specific storage policy.

## Related pages

- [[Host Adapters Reference]]
- [[Choosing import paths]]
- [[Styling and CSS setup]]
- [[Release Checklist]]
