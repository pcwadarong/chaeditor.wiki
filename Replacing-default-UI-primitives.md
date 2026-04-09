KO [[기본 UI 컴포넌트 교체하기]]

Use this guide when theme variables are not enough and your app needs to replace the actual UI shells rendered by `chaeditor`.
It focuses on `primitiveRegistry` as the package contract for swapping host-owned primitives into editor surfaces.

## When to read this

Use this page if:

- your product already has its own design-system button, input, popover, modal, or tooltip
- className hooks are not enough to make the package match the host shell
- you need a deliberate handoff between package logic and host-owned primitive components

Do not start here if you only need color, font, or token changes.
Those are usually better handled with `createChaeditorThemeVars()`.

## What you will get from this page

By the end of this page, you should be able to:

- decide whether primitive replacement is actually necessary
- start with the smallest useful `primitiveRegistry` override
- understand which package surfaces are affected by each primitive
- avoid the most common replacement mistakes

## Replaceable primitives

`primitiveRegistry` lets you replace:

- `Button`
- `Input`
- `Textarea`
- `Popover`
- `Modal`
- `Tooltip`

## Smallest useful example

You do not need to replace every primitive on day one.
Start with one shell and expand only if needed.

```tsx
import "chaeditor/styles.css";

import { MarkdownEditor } from "chaeditor/react";

const HostButton = (props) => (
  <button
    {...props}
    className={`host-button ${props.className ?? ""}`.trim()}
  />
);

const Example = () => (
  <MarkdownEditor
    contentType="article"
    onChange={() => {}}
    primitiveRegistry={{
      Button: HostButton,
    }}
    value=""
  />
);
```

This is usually enough to validate the replacement pattern before you change modal, tooltip, or popover shells.

## Typical rollout order

Recommended order:

1. start with `createChaeditorThemeVars()`
2. replace `Button`, `Input`, or `Textarea` only if the host shell still needs to match more closely
3. replace `Popover`, `Modal`, and `Tooltip` only after basic editor behavior is already stable

## What each primitive affects

| Primitive  | Usually matters for                            |
| ---------- | ---------------------------------------------- |
| `Button`   | toolbar buttons, modal actions, picker actions |
| `Input`    | embed forms, URL entry                         |
| `Textarea` | editor input shell                             |
| `Popover`  | toolbar token pickers and small overlays       |
| `Modal`    | image and video flows                          |
| `Tooltip`  | helper affordances and hover hints             |

## Common pitfalls

### Replacing everything too early

This makes it hard to tell whether a bug comes from package logic or host shell code.
First confirm the editor works with package primitives, then swap shells one at a time.

### Forgetting package CSS entirely

Even with custom shells, the package still expects its core layout and token CSS unless you are fully replacing that layer too.

### Replacing popover or modal shells without keeping class hooks

These shells usually need the package class hooks to preserve layout, positioning, and state styling.
Wrap the host component, but keep the incoming `className`-style props flowing through.

## Templates

Ready-to-adapt templates live in:

- [recipes/host-presets/README.md](../../recipes/host-presets/README.md)

Available presets include:

- Tailwind CSS
- Emotion
- styled-components
- vanilla-extract

## Related pages

- [[Integrating chaeditor in Next.js]]
- [[Styling and CSS setup]]
- [[Choosing import paths]]
