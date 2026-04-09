[[복잡한 표면과 host 소유권 판단하기]]

Use this page when the package defaults start to feel substantial enough that your team needs to decide whether to keep them, extend them, or replace them in the host app.

## Gallery slider and image viewer modal

### Keep the package default when

- You want markdown images and gallery blocks to work out of the box.
- The default zoom, thumbnail, and previous-next behavior is already close to your product needs.
- You do not need routing-aware deep linking or a branded media lightbox shell yet.

### Consider host ownership when

- The viewer must integrate with your own modal, analytics, routing, or gesture system.
- The action bar needs product-specific actions such as download, annotate, share, or asset library handoff.
- You need a different thumbnail rail, fullscreen shell, or media permission model.

### Implementation notes

- The package currently owns the default gallery slider and image viewer behavior.
- Image rendering can already be influenced through host adapters.
- If you replace the full viewer experience, keep the accessibility contract in mind: keyboard navigation, focus containment, zoom controls, and descriptive labels.

## Renderer code blocks

### Keep the package default when

- You need readable fenced code blocks with language labels.
- Your docs or content surfaces do not require executable snippets or product-specific annotations.
- Syntax highlighting consistency with another platform is not yet a hard requirement.

### Consider host ownership when

- Your design system requires a different code frame, toolbar, copy button, or annotation model.
- You need line emphasis, runnable examples, tabs, file groups, or interactive playgrounds.
- The rest of your docs platform already has a stronger code presentation standard.

### Implementation notes

- Code blocks are part of the markdown renderer pipeline rather than a separately mounted public component.
- Replacing them usually means working through renderer overrides or renderer-level structure changes, not just changing one leaf component.

## How to decide

Ask these questions first:

1. Is the package default already acceptable from a product and accessibility perspective?
2. Is the gap visual only, or does it affect routing, analytics, permissions, or interaction patterns?
3. Can the host extend the current contract, or does it need to own the whole surface?

If the answer is mostly visual, keep the package default longer.
If the answer changes product behavior or integration boundaries, host ownership becomes more reasonable.
