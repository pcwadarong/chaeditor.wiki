[[스타일 붙이기]]

This page explains how to choose between `chaeditor/styles.css` and `chaeditor/styles-lite.css`, where to import them, and what to verify when styling looks wrong in a consumer app.
Use it when styling decisions matter more than framework-specific setup details.

## When to read this

Use this page if:

- you need to pick a CSS entrypoint before wiring the full app integration
- math renders but looks broken
- the package looks correct in Storybook but different in a real consumer app
- you want a predictable pre-release smoke path for CSS and packaged assets

## What you will get from this page

By the end of this page, you should be able to:

- choose the correct CSS entrypoint for your app
- know where package CSS should be imported
- understand when `styles-lite.css` is a valid choice
- verify styling issues in a packed consumer setup instead of only in local source mode

## Start here

Choose one CSS entrypoint:

| Entry                       | Use when                                                       | Includes                                                |
| --------------------------- | -------------------------------------------------------------- | ------------------------------------------------------- |
| `chaeditor/styles.css`      | you want the safest default, or you render math                | package styles, Panda output, KaTeX styles, KaTeX fonts |
| `chaeditor/styles-lite.css` | you intentionally own KaTeX styling, or you do not render math | package styles without KaTeX runtime styles             |

Recommended default:

```tsx
import "chaeditor/styles.css";
```

Lighter option:

```tsx
import "chaeditor/styles-lite.css";
```

If you use `styles-lite.css` and render math, also import:

```tsx
import "chaeditor/styles-lite.css";
import "katex/dist/katex.min.css";
```

## Where to import CSS

Import package CSS once from your global app entry.

Common places:

- Next.js App Router: `app/layout.tsx`
- Vite or CRA: `src/main.tsx`
- Storybook or docs shell: the root preview entry

Avoid importing package CSS separately from many feature files unless your app deliberately uses route-level CSS splitting.

## When to choose `styles.css`

Use `styles.css` when:

- you want the default package look without extra setup
- your renderer uses math
- you do not want to manage KaTeX styles or fonts separately
- you are debugging a consumer app and want the simplest baseline first

## When to choose `styles-lite.css`

Use `styles-lite.css` when:

- your app already imports `katex/dist/katex.min.css`
- your app does not render math
- you want the package CSS bundle to stay smaller
- your design system already owns the math styling decision

## Quick consumer smoke test

Use this when you want confidence before publish:

```bash
pnpm run build
pnpm run verify:package-surface
pnpm pack --pack-destination .tmp

mkdir -p ../chaeditor-consumer-smoke
cd ../chaeditor-consumer-smoke
pnpm create vite . --template react-ts
pnpm add file:../chaeditor/.tmp/chaeditor-0.1.0.tgz
```

Then import the package as a real consumer would:

```tsx
import "chaeditor/styles.css";
import { MarkdownRenderer } from "chaeditor/react";
```

This catches issues such as:

- missing packed assets
- broken CSS output
- KaTeX regressions
- font regressions
- export-map problems that only show up after packing

## Common pitfalls

### Math renders but looks broken

Usually one of these is true:

- you imported `styles-lite.css` but forgot `katex/dist/katex.min.css`
- KaTeX CSS is imported, but the final built app does not include the KaTeX font files
- your consumer app imports package CSS conditionally and the renderer path loads before the styles do

### Icons or images look fine in Storybook but different in the consumer app

Check the packed package, not only local source imports.
The most reliable verification path is:

```bash
pnpm run build
pnpm run verify:package-surface
pnpm pack --pack-destination .tmp
```

### Package CSS is imported from too many feature files

This makes CSS load order harder to reason about and complicates debugging.
Prefer a single global import unless your app intentionally splits CSS by route.

## Related pages

- [[Choosing import paths]]
- [[Integrating chaeditor in Next.js]]
- [[Release Checklist]]
