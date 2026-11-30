---
title: Light and dark mode
description: Dark survey Styles and survey links that follow the visitor's device.
---

Surveys take their colours from the **Style** (Admin › survey › Settings › **Survey styling**).

## Dark Styles

When the Style colours are dark (the box background, or the page background without a box colour), the survey switches to light text by itself: questions, answers, inputs, buttons and the end screen. A light brand button on a dark card gets dark text.

## Optional dark colours

Under **Survey styling** the colour fields have two tabs, **Light** and **Dark (optional)**. Fill the Dark tab when the survey is shown in both modes:

- An empty dark field uses the light colour.
- A light colour in a dark field is ignored (a default dark is used), and the Admin warns about it.

Who picks the mode:

| Where | Mode |
|---|---|
| Survey link | The visitor's device (`prefers-color-scheme`). Add `?mode=dark` or `?mode=light` to the link to force one. |
| Popup SDKs | Their own `appearance` option. The popup SDK passes it to this SDK. |

Without dark colours nothing is forced: the Style decides, as before.

## In the SDK

Since 2.2.44, the SDK picks the palette for each survey container:

- A Style with a dark background (`boxBackgroundColor`, or `backgroundColor` when there is no box) renders with a dark palette. Light Styles look exactly as before.
- The container gets `data-mf-mode="dark"` (or `"light"`), and the default stylesheet swaps every `--mf-*` colour token for the dark ones.
- The Style's optional `dark` block (same keys as the Style) sets the card, answer box and brand colours in dark mode. Without it, the default dark tokens are used.

Force the palette with the `mode` option. It works on `generate()` and `previewQuestion()`:

```ts
await form.generate("survey-root", {
  mode: "dark", // "light" | "dark" | "auto" (default: follow the Style)
});
```

Use `mode` when your app has its own light and dark theme and the survey should follow it.

To change the colours, override the tokens on the survey container, not on `:root`. The dark tokens are set on the container, so a `:root` override does not reach them. See [Default values](/surveys/guides/customization/#default-values-shipped-with-the-sdk).
