KO [[릴리즈 전 체크리스트]]

Use this checklist when a change affects how consumers install, import, style, or render the package.
It is intended for release-sensitive changes rather than routine feature verification.

## When to read this

Use this page if:

- you changed package exports, CSS entrypoints, or build output
- you touched packaged assets such as fonts or bundled styles
- you updated installation examples or public import guidance
- you want a pre-release checklist that reflects how consumers actually install the package

## What you will get from this page

By the end of this page, you should have:

- a baseline command sequence for release-sensitive changes
- a higher-confidence smoke path using a packed tarball
- a visual checklist for renderer, assets, and embed flows
- a structural checklist for exports, docs, and packaged files

## Run these first

```bash
pnpm run build
pnpm run verify:package-surface
npm pack --dry-run
```

Use these as the baseline whenever you touch:

- `package.json` exports
- CSS entrypoints
- generated build output
- packaged assets such as fonts
- install or import examples

## Higher-confidence smoke test

If the change is release-sensitive, install the packed tarball into a temporary consumer app:

```bash
pnpm run build
pnpm run verify:package-surface
pnpm pack --pack-destination .tmp

mkdir -p ../chaeditor-consumer-smoke
cd ../chaeditor-consumer-smoke
pnpm create vite . --template react-ts
pnpm add file:../chaeditor/.tmp/chaeditor-0.1.0.tgz
```

Then import the package exactly as a consumer would:

```tsx
import "chaeditor/styles.css";
import { MarkdownRenderer } from "chaeditor/react";
```

## What to verify visually

Check at least the following:

- package CSS loads at all
- math renders with the expected KaTeX styling
- fonts and icons look correct
- preview cards still render
- image, file, and video flows still insert the expected markdown

## What to verify structurally

Confirm that:

- subpath imports still resolve
- root import remains compatibility-only and example docs still prefer subpaths
- packed files include expected CSS and assets
- `README.md` and `README.ko.md` still match the published package surface
- related wiki pages are updated if public usage changed

## Common pitfalls

### Verifying only against the source workspace

A local workspace can hide packed-file regressions.
For release-sensitive changes, use the tarball install path at least once.

### Forgetting documentation updates after changing exports

If public usage changed, update the README and the relevant wiki pages in the same release window.
Otherwise the package surface and the docs drift apart quickly.

### Treating visual checks as optional for CSS or asset changes

Styles, fonts, icons, and preview cards can all regress while build commands still pass.
For those changes, a quick visual pass is still part of the release contract.

## Related pages

- [[Integrating chaeditor in Next.js]]
- [[Styling and CSS setup]]
- [[Choosing import paths]]
