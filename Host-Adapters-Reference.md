KO [[Host Adapter 레퍼런스]]

This page is the TypeScript contract reference for all adapters in `chaeditor`.
Read it when you need the exact function signature, parameter types, or return shape of a specific adapter.

<br/>

## When to read this

Use this page if:

- you already know that your app needs host adapters and now need the exact contract
- you are implementing API routes or a client adapter layer and need the payload shape
- you are reviewing an integration and want to confirm which adapters belong to the editor, renderer, or both

If you still need a step-by-step setup order, start with [[Integrating chaeditor in Next.js]].

<br/>

## What you will get from this page

By the end of this page, you should be able to:

- distinguish renderer adapters from editor adapters
- identify the shared types used across adapter contracts
- implement each adapter with the correct input and output shape
- understand what the package falls back to when an adapter is omitted

<br/>

## Two adapter shapes

The package has two adapter shapes, one per component surface:

| Type                           | Used by                                      |
| ------------------------------ | -------------------------------------------- |
| `MarkdownRendererHostAdapters` | `MarkdownRenderer` and any read-only surface |
| `MarkdownEditorHostAdapters`   | `MarkdownEditor`, toolbar, and embed modals  |

`MarkdownEditorHostAdapters` extends `MarkdownRendererHostAdapters`, so every renderer adapter is also valid in the editor.

```ts
// chaeditor/react or chaeditor/core

type MarkdownRendererHostAdapters = {
  fetchLinkPreviewMeta?: FetchLinkPreviewMeta;
  imageViewerLabels?: Partial<MarkdownImageViewerLabels>;
  renderImage?: HostImageRenderer;
  resolveAttachmentHref?: ResolveAttachmentHref;
};

type MarkdownEditorHostAdapters = MarkdownRendererHostAdapters & {
  uploadFile?: UploadEditorFile;
  uploadImage?: UploadEditorImage;
  uploadVideo?: UploadEditorVideo;
};
```

<br/>

## Supporting types

Several adapters share these common types:

```ts
type EditorContentType = "article" | "project" | "resume";

type EditorImageUploadKind = "content" | "thumbnail";

type EditorAttachment = {
  contentType: string;
  fileName: string;
  fileSize: number;
  url: string;
};

type LinkEmbedData = {
  description: string;
  favicon: string | null;
  image: string | null;
  siteName: string;
  title: string;
  url: string;
};

type PreviewImageSource = string | { src: string };
```

<br/>

## Adapter signatures

### `uploadImage`

Uploads an image file and returns the final public URL.

```ts
type UploadEditorImage = (payload: {
  contentType: EditorContentType;
  file: File;
  imageKind: EditorImageUploadKind;
}) => Promise<string>;
```

**`contentType`** — The editor context (`'article'`, `'project'`, or `'resume'`). Use this to route the upload to the correct storage bucket or CDN prefix if your app needs that distinction.

**`imageKind`** — Either `'content'` (a markdown-embedded image) or `'thumbnail'` (a cover or preview image). Use this if your CDN or processing pipeline needs different treatment for the two use cases.

**If omitted:** Image upload UI can still render, but inserting a file-backed image requires a host implementation.

### `uploadFile`

Uploads an attachment file and returns the attachment metadata the editor embeds into markdown.

```ts
type UploadEditorFile = (payload: {
  contentType: EditorContentType;
  file: File;
}) => Promise<EditorAttachment>;
```

**Return shape:**

```ts
type EditorAttachment = {
  contentType: string; // MIME type
  fileName: string; // Display name embedded in markdown
  fileSize: number; // Byte count
  url: string; // Final public URL
};
```

**If omitted:** Attachment UI can still appear, but upload-specific actions should stay disabled.

### `uploadVideo`

Uploads a video file with optional progress reporting and cancellation support.

```ts
type UploadEditorVideo = (payload: {
  contentType: EditorContentType;
  file: File;
  onProgress?: (percentage: number) => void;
  signal?: AbortSignal;
}) => Promise<string>;
```

**`onProgress`** — Called with a 0–100 percentage. Useful for progress bars in the upload UI.

**`signal`** — Forward this to `fetch()` or your upload SDK to support abort. If the user cancels the upload, the editor aborts the associated `AbortController`, which fires this `signal`.

**If omitted:** Video helpers fall back to URL-only insertion flows.

### `fetchLinkPreviewMeta`

Fetches OG or metadata for a pasted URL so the editor can render a rich link preview card.

```ts
type FetchLinkPreviewMeta = (
  url: string,
  signal?: AbortSignal,
) => Promise<LinkEmbedData | null>;
```

Your implementation should:

1. receive the URL from the editor
2. proxy the request through your own server route rather than calling third-party OG endpoints directly from the client
3. return `null` if the URL cannot be previewed or the request is aborted

**If omitted:** Link preview components fall back to plain link rendering.

### `resolveAttachmentHref`

Resolves the href stored in markdown to the final URL the host app should navigate to.

```ts
type ResolveAttachmentHref = (payload: {
  fileName: string;
  href: string;
}) => string | null;
```

Use this when your app stores attachment URLs as relative paths, signed token paths, or logical identifiers rather than final public URLs.
Return `null` to fall back to the original markdown `href` (the attachment card and its download button still render).

**If omitted:** The renderer uses the original `href` from markdown as-is.

### `renderImage`

Renders an image node using a host-provided image primitive instead of the default `<img>`.

```ts
type HostImageRenderProps = {
  alt: string;
  className?: string;
  fill?: boolean;
  sizes?: string;
  src: PreviewImageSource;
};

type HostImageRenderer = (props: HostImageRenderProps) => React.ReactNode;
```

**`fill`** — `true` when the image is expected to fill an absolutely positioned frame, for example inside a gallery card.
If you use Next.js `<Image>`, pass `fill` through directly in that case.

**`src`** — Either a plain `string` URL or an object with a `.src` string property.
Normalize it before passing to a framework-specific image component.

```tsx
const adapters = {
  renderImage: ({ alt, className, fill, sizes, src }) => (
    <Image
      alt={alt}
      className={className}
      fill={fill}
      sizes={sizes}
      src={typeof src === "string" ? src : src.src}
    />
  ),
};
```

**If omitted:** The package uses a default `<img>`-based renderer.

### `imageViewerLabels`

Provides localized or custom labels for the built-in image viewer modal.

```ts
type MarkdownImageViewerLabels = {
  actionBarAriaLabel: string;
  closeAriaLabel: string;
  fitToScreenAriaLabel: string;
  imageViewerAriaLabel?: string;
  locateSourceAriaLabel: string;
  nextAriaLabel: string;
  openAriaLabel: string;
  previousAriaLabel: string;
  selectForFrameAriaLabel: string;
  selectForFrameLabel: string;
  thumbnailListAriaLabel: string;
  zoomInAriaLabel: string;
  zoomOutAriaLabel: string;
};
```

The prop accepts `Partial<MarkdownImageViewerLabels>`, so you can override only the labels you need. All fields are strings; `imageViewerAriaLabel` is optional.

Use this when the built-in viewer stays in place but the copy must match your product language or accessibility policy.

**If omitted:** The package uses default labels.

<br/>

## Common pitfalls

### Returning framework-specific data instead of the contract shape

Adapters should return the package contract, not a raw SDK response.
Convert storage or API payloads before returning them to the editor or renderer.

### Calling third-party OG endpoints directly from the client

`fetchLinkPreviewMeta` should typically go through your own server route.
This keeps tokens, rate limiting, and error handling under host control.

### Treating renderer and editor adapters as separate systems

`MarkdownEditorHostAdapters` extends `MarkdownRendererHostAdapters`.
If the same app uses both surfaces, define shared adapters once and add editor-only adapters on top.

