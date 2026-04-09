[[기본 UI 컴포넌트 교체하기]]

Use this guide when theme variables are not enough and your app needs to replace the actual UI shells rendered by `chaeditor`.
It focuses on `primitiveRegistry` as the package contract for swapping host-owned primitives into editor surfaces.

`primitiveRegistry` lets you replace:

- `Button`
- `Input`
- `Textarea`
- `Popover`
- `Modal`
- `Tooltip`

## When you need this

Use `primitiveRegistry` when:

- your product already has a design system button, input, modal, or tooltip
- className hooks are not enough
- the package visuals need to match host UI shells exactly

Do not start with `primitiveRegistry` if you only need:

- color changes
- font changes
- spacing or token changes

Those are better handled with `createChaeditorThemeVars()`.

## Smallest useful example

You do not need to replace every primitive on day one.
Start with one shell and expand only if needed.

```tsx
import 'chaeditor/styles.css';

import { MarkdownEditor } from 'chaeditor/react';

const HostButton = props => (
  <button {...props} className={`host-button ${props.className ?? ''}`.trim()} />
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

This is often enough to validate the replacement pattern before you change modal, tooltip, or popover shells.

## Typical rollout order

Recommended order:

1. start with `createChaeditorThemeVars()`
2. replace `Button`, `Input`, or `Textarea` only if the host shell still needs to match more closely
3. replace `Popover`, `Modal`, and `Tooltip` only after basic editor behavior is already stable

## What each primitive affects

| Primitive | Usually matters for |
| --- | --- |
| `Button` | toolbar buttons, modal actions, picker actions |
| `Input` | embed forms, URL entry |
| `Textarea` | editor input shell |
| `Popover` | toolbar token pickers and small overlays |
| `Modal` | image and video flows |
| `Tooltip` | helper affordances and hover hints |

## Common mistakes

### Replacing everything too early

This makes it hard to tell whether a bug comes from package logic or host shell code.
First confirm the editor works with package primitives, then swap shells one at a time.

### Forgetting package CSS entirely

Even with custom shells, the package still expects its core layout and token CSS unless you are fully replacing that layer too.

### Replacing popover or modal shells without matching class hooks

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

## Related docs

- [[CSS Setup]](./css-setup.md)
- [Next.js Integration](./nextjs-integration.md)
- [Package Surface and Import Matrix](./package-surface-and-import-matrix.md)