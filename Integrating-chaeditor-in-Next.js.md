KO [[Next.js에서 chaeditor 붙이기]]

This guide is for people integrating `chaeditor` into a Next.js App Router project for the first time.
It is written as a practical walkthrough so you can create the right files, wire the right routes, and know what to verify before release.

By the end of this guide, you should have all of the following working:

- `MarkdownRenderer` rendering safely on the server
- `MarkdownEditor` running in a client component
- image, attachment, and video upload routes wired into the editor
- OG or link preview cards showing up when users paste links
- a clear checklist for what to verify before shipping

## When to read this first

Use this guide if:

- you are trying `createDefaultHostAdapters()` for the first time
- you want to know exactly which files to create
- uploads and preview fetching still feel ambiguous
- you want a step-by-step setup, not only API reference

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

For a first integration, the mental model is simple:

- editor UI lives in a client component
- uploads and preview fetching live in app routes
- the renderer can safely run on the server

## Shortest recommended path

The least confusing setup order is:

1. Import the global CSS entry first.
2. Mount `MarkdownRenderer` and `MarkdownEditor` once each.
3. Confirm typing and basic UI before adding adapters.
4. Add `createDefaultHostAdapters()`.
5. Create the four expected route files.
6. Test image upload, file attachment, and link paste once each.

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

In practice, that means:

- `chaeditor` owns the UI and markdown conventions
- your app owns storage, auth, DB writes, CDN URLs, and preview fetch policy

The editor only needs final public URLs and preview metadata back from your app layer.

## Common integration pattern

Recommended shape in a Next.js app:

1. server route or server action handles upload and persistence
2. the client editor calls host adapters
3. the renderer uses host adapters only for rendering or metadata lookup

## File map before you start

If you use `createDefaultHostAdapters()`, a typical first-pass layout looks like this:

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

The smallest useful starting set is:

- `app/layout.tsx` for the global CSS import
- `app/article/EditorClient.tsx` for the editor
- `app/api/link-preview/route.ts` for preview cards

Add the upload routes as soon as you need image, file, or video insertion.

## Route convention with `createDefaultHostAdapters()`

If you want the shortest path, use `createDefaultHostAdapters()` from `chaeditor/default-host`.

```tsx
'use client';

import { useState } from 'react';

import { createDefaultHostAdapters } from 'chaeditor/default-host';
import { MarkdownEditor } from 'chaeditor/react';

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState('');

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

This helper expects these files in your app:

- `app/api/attachments/route.ts`
- `app/api/images/route.ts`
- `app/api/videos/route.ts`
- `app/api/link-preview/route.ts`

This helper is useful when you want the editor-side wiring to stay short and keep host-specific behavior inside route handlers.
If your product already has fixed API paths, it may be cleaner to pass adapters manually instead of forcing your app to match these defaults.

Expected request and response shapes:

| File | Method | Request | Response JSON |
| --- | --- | --- | --- |
| `app/api/attachments/route.ts` | `POST` | `multipart/form-data` with `file`, `contentType` | `{ url, fileName, fileSize, contentType }` |
| `app/api/images/route.ts` | `POST` | `multipart/form-data` with `file`, `contentType`, `imageKind` | `{ url }` |
| `app/api/videos/route.ts` | `POST` | `multipart/form-data` with `file`, `contentType` | `{ url }` |
| `app/api/link-preview/route.ts` | `GET` | query string `?url=...` | `{ title, description, siteName, image, favicon, url }` |

If your app already has different route names, either:

- pass adapters manually instead of using `createDefaultHostAdapters()`
- or use `createFetchLinkPreviewMeta({ endpoint: '/your-route' })` for preview cards only

## Step 1. Import the global CSS

The simplest place is usually `app/layout.tsx`.

```tsx
import 'chaeditor/styles.css';

import type { ReactNode } from 'react';

type Props = {
  children: ReactNode;
};

const RootLayout = ({ children }: Props) => {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
};

export default RootLayout;
```

If your app intentionally owns KaTeX CSS already, you can switch to `styles-lite.css`.
For a first integration, `styles.css` is the safer default.

## Step 2. Mount the editor before adding adapters

Do not start with uploads and preview routes all at once.
You want one checkpoint where plain authoring already works, so later failures are easier to isolate.

`app/article/EditorClient.tsx`

```tsx
'use client';

import { useState } from 'react';

import { MarkdownEditor } from 'chaeditor/react';

const EditorClient = () => {
  const [value, setValue] = useState('# Hello chaeditor');

  return <MarkdownEditor contentType="article" onChange={setValue} value={value} />;
};

export default EditorClient;
```

At this stage, verify:

- the toolbar renders
- typing updates local state
- popovers and dialogs are visible and not visually broken

## Step 3. Add adapters

Once basic typing works, wire the host adapters.

`app/article/EditorClient.tsx`

```tsx
'use client';

import { useState } from 'react';

import { createDefaultHostAdapters } from 'chaeditor/default-host';
import { MarkdownEditor } from 'chaeditor/react';

const adapters = createDefaultHostAdapters();

const EditorClient = () => {
  const [value, setValue] = useState('');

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

From this point on, the route files need to exist for the full feature flow to work.

## Concrete file example: `app/api/link-preview/route.ts`

`chaeditor/core` exposes `extractEmbedMetaFromHtml()` so the route can stay small.

```ts
import { NextRequest, NextResponse } from 'next/server';

import { extractEmbedMetaFromHtml } from 'chaeditor/core';

export const GET = async (request: NextRequest) => {
  const url = request.nextUrl.searchParams.get('url');

  if (!url) {
    return NextResponse.json({ error: 'Missing url' }, { status: 400 });
  }

  const response = await fetch(url, {
    headers: {
      'user-agent': 'chaeditor-link-preview/1.0',
    },
  });

  if (!response.ok) {
    return NextResponse.json({ error: 'Link preview request failed' }, { status: 502 });
  }

  const html = await response.text();

  return NextResponse.json(extractEmbedMetaFromHtml(url, html));
};
```

This is the route the editor calls when a user pastes a normal web link and expects a preview card.
If preview cards do not appear, this is the first file to inspect.

## Concrete file example: `app/api/images/route.ts`

Your app owns storage and persistence. The package only expects a public URL back.

```ts
import { NextResponse } from 'next/server';

export const POST = async (request: Request) => {
  const formData = await request.formData();
  const file = formData.get('file');
  const contentType = formData.get('contentType');
  const imageKind = formData.get('imageKind');

  if (!(file instanceof File)) {
    return NextResponse.json({ error: 'Missing file' }, { status: 400 });
  }

  // TODO: upload the file to your storage provider here.
  // contentType and imageKind are available if your storage path depends on them.
  const publicUrl = `https://cdn.example.com/images/${encodeURIComponent(file.name)}`;

  return NextResponse.json({
    contentType,
    imageKind,
    url: publicUrl,
  });
};
```

Apply the same pattern to:

- `app/api/attachments/route.ts`, returning `{ url, fileName, fileSize, contentType }`
- `app/api/videos/route.ts`, returning `{ url }`

## Step 4. Implement the upload routes

In practice, the fastest path is to finish the image route first and then copy the same pattern for attachments and videos.

Keep these rules in mind:

- the returned `url` must be a public URL the browser can actually load
- the editor does not care which storage provider you use
- DB persistence is optional, but the response JSON is what the editor uses immediately

For attachments, a fuller payload is usually the most useful:

```ts
return NextResponse.json({
  contentType: file.type,
  fileName: file.name,
  fileSize: file.size,
  url: publicUrl,
});
```

## Step 5. Implement the preview route

The preview route is small, but it matters a lot to perceived polish.
If pasted links stay blank, the editor feels half-connected even when uploads already work.

The minimum flow is:

- accept `?url=...`
- fetch that page's HTML
- run `extractEmbedMetaFromHtml()`
- return `{ title, description, siteName, image, favicon, url }`

In production, you will usually also want:

- SSRF protection
- timeouts
- allowlists or blocklists
- a stable user-agent
- caching

## Step 6. Verify the integration is actually complete

Do not stop at “the editor renders.”
Click through the real user actions once:

- typing updates the editor value
- uploading an image inserts markdown and a usable image URL
- attaching a file inserts a download link
- inserting a video stores a public URL
- pasting a normal web link shows a preview card
- if you render math, formulas are styled correctly

Before release, a packed tarball smoke test is still the safer final check.
That workflow is documented in `CONTRIBUTING.md`.

## Common failure points

- Preview cards do not show
  - `app/api/link-preview/route.ts` is missing
  - the route exists but does not return the expected JSON shape
- Upload succeeds but rendering is broken
  - the returned `url` is an internal storage URL or otherwise not browser-accessible
- Math renders incorrectly
  - the app uses `styles-lite.css` but does not also import `katex/dist/katex.min.css`
- It works locally but breaks in a consumer app
  - test the packed tarball, not only `pnpm link`
  - asset, CSS, font, and export-map issues often appear only after packing

## Notes

- If you already have a design system, use `primitiveRegistry` instead of reusing the bundled Panda primitive shells.
- If you only need the markdown renderer on the server, you can use `chaeditor/react` plus `chaeditor/styles.css` without adopting the editor surface.