KO [[마크다운 문법과 커스텀 지시어]] | EN Markdown syntax and custom directives

`chaeditor` renders standard Markdown (GFM) plus a set of custom directives that the toolbar produces. This page documents that custom surface so you can **sanitize, migrate, or generate stored content** on the host side without guessing.

All of the syntax below is what `MarkdownRenderer` understands and what `MarkdownEditor`'s toolbar serializes. Content is a plain Markdown string; there is no proprietary document model.

## Standard Markdown

Anything supported by [remark-gfm](https://github.com/remarkjs/remark-gfm) works: headings, lists, task lists (`- [ ]`), tables, blockquotes, inline/fenced code, links, and images. Soft line breaks are honored (remark-breaks).

## Block directives

Block directives are fenced with `:::` on their own lines and can nest.

| Syntax | Meaning |
| --- | --- |
| `:::toggle <title>` … `:::` | Collapsible section. The title may start with `#`–`####` to set a heading level, e.g. `:::toggle ## Details`. |
| `:::align left\|center\|right` … `:::` | Alignment wrapper for the enclosed block(s). |
| `:::gallery` … `:::` | Image gallery. Each line inside is a standard image (`![alt](src)`); the viewer treats them as one gallery. |

Example:

```md
:::toggle ## Setup steps
:::align center
![Diagram](https://example.com/diagram.png)
:::
:::
```

## Subtext

A line beginning with `-# ` renders as small, muted subtext:

```md
-# Last updated 2026-07-08
```

## Custom tags

These single-line tags render rich embeds. Attribute values are HTML-attribute-encoded.

| Tag | Purpose |
| --- | --- |
| `<Video provider="youtube" id="<11-char id>" />` | YouTube embed. |
| `<Video provider="upload" src="<url>" />` | Uploaded video (`<video>` element). |
| `<Attachment href="<url>" name="<file name>" size="<bytes>" type="<mime>" />` | Downloadable attachment card. `size` and `type` are optional. |
| `<Math block="true">…formula…</Math>` | KaTeX math. Omit `block="true"` for inline display. |
| `<YouTube id="<id>" />` | Legacy YouTube embed (prefer `<Video provider="youtube" …>`). |

> Security: `href`/`src` values on custom tags and images are sanitized on render — only `http(s)` and root-relative paths are allowed. Unsafe schemes (`javascript:`, `data:`, …) are dropped.

## Inline directives

Inline styling is encoded as Markdown links whose destination starts with `#md-`. The link text is the styled content.

| Syntax | Meaning |
| --- | --- |
| `[text](#md-color:RRGGBB)` | Text color (6-digit hex, no `#`). |
| `[text](#md-bg:RRGGBB)` | Background/highlight color. |
| `[text](#md-style:color=RRGGBB;background=RRGGBB)` | Combined color + background. |
| `[text](#md-underline:)` | Underline. |
| `[text](#md-spoiler:)` | Spoiler (revealed on interaction). |
| `[label](#md-math:<url-encoded formula>)` | Inline math; the formula is URL-encoded. |

## Link render modes

A normal link can opt into a richer presentation via its Markdown **title**:

| Title | Rendering |
| --- | --- |
| _(none)_ | Plain link. |
| `"preview"` | Inline preview. |
| `"card"` | Link preview card (needs the `fetchLinkPreviewMeta` adapter). |
| `"embed"` | Embedded content. |
| `"noembed"` | Force plain link even if a card would otherwise apply. |

Example: `[Example](https://example.com "card")`.

## Mermaid diagrams

A fenced code block tagged `mermaid` renders as a diagram:

````md
```mermaid
graph LR
  A --> B
```
````

## Data blocks

Fences tagged `sequence`, `steps`, `flow`, `compare`, `bars`, `trend`, `share`, or `stats` render as diagrams and charts. See [[Drawing diagrams and charts with data blocks]] for the syntax. They ship in the version after `0.2.0`.

## See also

- [[Host Adapters Reference]] — the `fetchLinkPreviewMeta` and `imageViewerLabels` adapters referenced above.
- [[Styling and CSS setup]] — required styles, including KaTeX for math.
