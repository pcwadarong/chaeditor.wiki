KO [[릴리즈 전 체크리스트]]

Use this checklist when a change affects how consumers install, import, style, or render the package.
It is intended for release-sensitive changes rather than routine feature verification.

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

If the change is release-sensitive, install the packed tarball into a temporary consumer app.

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
import 'chaeditor/styles.css';
import { MarkdownRenderer } from 'chaeditor/react';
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

## Related docs

- [[Integrating chaeditor in Next.js]]
- [[Styling and CSS setup]]
- [[Choosing import paths]]