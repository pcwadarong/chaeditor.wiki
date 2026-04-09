KO [[복잡한 표면과 host 소유권 판단하기]]

Use this page when the package defaults start to feel substantial enough that your team needs to decide whether to keep them, extend them, or replace them in the host app.
It focuses on the larger built-in surfaces that are more than a single primitive swap.

## When to read this

Use this page if:

- the default gallery, image viewer, or code block surface feels close but not final
- your team is deciding whether to keep package UI or move a larger surface into host ownership
- the change affects routing, analytics, gestures, media actions, or product-specific interaction rules

## What you will get from this page

By the end of this page, you should be able to:

- decide whether a complex surface can stay package-owned for now
- identify the signals that justify host ownership
- separate visual gaps from behavior and integration gaps
- keep accessibility concerns in view when replacing larger surfaces

## Gallery slider and image viewer modal

### Keep the package default when

- you want markdown images and gallery blocks to work out of the box
- the default zoom, thumbnail, and previous-next behavior is already close to your product needs
- you do not need routing-aware deep linking or a branded media lightbox shell yet

### Consider host ownership when

- the viewer must integrate with your own modal, analytics, routing, or gesture system
- the action bar needs product-specific actions such as download, annotate, share, or asset-library handoff
- you need a different thumbnail rail, fullscreen shell, or media permission model

### Implementation notes

- the package owns the default gallery slider and image viewer behavior
- image rendering can already be influenced through host adapters
- if you replace the full viewer experience, keep the accessibility contract in mind: keyboard navigation, focus containment, zoom controls, and descriptive labels

## Renderer code blocks

### Keep the package default when

- you need readable fenced code blocks with language labels
- your docs or content surfaces do not require executable snippets or product-specific annotations
- syntax highlighting consistency with another platform is not yet a hard requirement

### Consider host ownership when

- your design system requires a different code frame, toolbar, copy button, or annotation model
- you need line emphasis, runnable examples, tabs, file groups, or interactive playgrounds
- the rest of your docs platform already has a stronger code presentation standard

### Implementation notes

- code blocks are part of the markdown renderer pipeline rather than a separately mounted public component
- replacing them usually means working through renderer overrides or renderer-level structure changes, not only changing one leaf component

## How to decide

Ask these questions first:

1. Is the package default already acceptable from a product and accessibility perspective?
2. Is the gap visual only, or does it affect routing, analytics, permissions, or interaction patterns?
3. Can the host extend the current contract, or does it need to own the whole surface?

If the answer is mostly visual, keep the package default longer.
If the answer changes product behavior or integration boundaries, host ownership becomes more reasonable.

## Common pitfalls

### Replacing a large surface for styling reasons only

If the gap is mainly visual, theme variables, primitive replacement, or image adapters may be enough.
Full host ownership is usually justified only when the behavior boundary changes.

### Forgetting accessibility when replacing the viewer

Image viewers and gallery sliders carry keyboard, focus, and labeling expectations.
Those contracts do not disappear just because the shell changes.

### Treating code blocks as an isolated component

Code blocks belong to the markdown rendering pipeline.
Major changes usually need renderer-level decisions, not only a leaf component swap.

## Related pages

- [[Host Adapters Reference]]
- [[Replacing default UI primitives]]
- [[Integrating chaeditor in Next.js]]
