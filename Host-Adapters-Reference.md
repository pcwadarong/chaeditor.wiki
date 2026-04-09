KO [[Host Adapter 레퍼런스]]

This page is the TypeScript-first reference for all adapters in `chaeditor`.
Read it when you need the exact function signature, parameter types, or the return shape of a specific adapter.

For guidance on which adapters to wire first, see `Introduction / Host Adapters` in Storybook or the [Next.js integration guide](./nextjs-integration.md).

<br/>

## Two adapter shapes

The package exposes two adapter types depending on which surface you are wiring:

| Type | Used by |
| --- | --- |
| `MarkdownRendererHostAdapters` | `MarkdownRenderer` and any read-only surface |
| `MarkdownEditorHostAdapters` | `MarkdownEditor`, toolbar, and embed modals |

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

---

## Supporting types

Before reading each adapter's signature, note the shared types they depend on:

```ts
type EditorContentType = 'article' | 'project' | 'resume';

type EditorImageUploadKind = 'content' | 'thumbnail';

type EditorAttachment = {
  contentType: string;
  fileName: string;
  fileSize: number;
  url: string;
};

type LinkEmbedData = {
  // Shape provided by package internals. Your API layer should return
  // an object that matches this shape. Inspect via chaeditor/core if needed.
};

type PreviewImageSource = string | { src: string };
```

---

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

---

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
  fileName: string;    // Display name embedded in markdown
  fileSize: number;    // Byte count
  url: string;         // Final public URL
};
```

**If omitted:** Attachment UI can still appear, but upload-specific actions should stay disabled.

---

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

**`signal`** — Forward this to `fetch()` or your upload SDK to support abort. The editor calls `signal.abort()` if the user cancels the upload.

**If omitted:** Video helpers fall back to URL-only insertion flows.

---

### `fetchLinkPreviewMeta`

Fetches OG/metadata for a pasted URL so the editor can render a rich link preview card.

```ts
type FetchLinkPreviewMeta = (
  url: string,
  signal?: AbortSignal,
) => Promise<LinkEmbedData | null>;
```

This function is called when a user pastes a URL that the editor tries to embed as a preview card. Your implementation should:

1. Receive the URL from the editor.
2. Proxy the request to a server-side route (never call a third-party OG endpoint directly from the client).
3. Return `null` if the URL cannot be previewed or the request is aborted.

**If omitted:** Link preview components fall back to plain link rendering.

---

### `resolveAttachmentHref`

Resolves the href stored in markdown to the final URL the host app should navigate to.

```ts
type ResolveAttachmentHref = (payload: {
  fileName: string;
  href: string;
}) => string | null;
```

**When you need this:** If your app stores attachment URLs as relative paths, signed token paths, or logical identifiers rather than final public URLs, use this adapter to resolve them at render time.

Return `null` to suppress the link entirely.

**If omitted:** The renderer uses the original `href` from markdown as-is.

---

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

**`fill`** — `true` when the image is expected to fill an absolutely-positioned frame (for example, inside a gallery card). When `fill` is `true` and you use Next.js `<Image>`, pass `fill` to it directly. Without `fill`, use `width` and `height` inferred from the image or layout.

**`src`** — Either a plain `string` URL or an object with a `.src` string property. Normalize it before passing to Next.js `<Image>`:

```tsx
// Next.js example
const adapters = {
  renderImage: ({ alt, className, fill, sizes, src }) => (
    <Image
      alt={alt}
      className={className}
      fill={fill}
      sizes={sizes}
      src={typeof src === 'string' ? src : src.src}
    />
  ),
};
```

**If omitted:** The package uses a default `<img>`-based renderer.

---

### `imageViewerLabels`

Provides localized or custom ARIA labels for the built-in image viewer modal.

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

The `adapters` prop accepts `Partial<MarkdownImageViewerLabels>`, so you only need to provide the labels you want to override.

**If omitted:** The package uses built-in English labels.

---

## Quick integration checklist

Wire these adapters in this order for a complete first integration:

1. `uploadImage` — so image upload produces a real hosted URL
2. `resolveAttachmentHref` — so attachment links follow host routing rules
3. `fetchLinkPreviewMeta` — so link embeds show OG previews instead of plain links
4. `uploadFile` — so attachment upload produces real metadata
5. `uploadVideo` — if the editor surface needs file-backed video upload
6. `renderImage` — if your app relies on a framework image primitive elsewhere and needs consistency

`imageViewerLabels` is optional and only needed when localizing the image viewer UI.