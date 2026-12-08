# Pixelate design

How Pixelate looks as built, for agents making visual changes. Update this file in the same commit as any visual change. There is no DECISIONS.md yet; if one is added, it outranks this file.

## Overview

A one-screen tool on a near-black page: a huge hot-pink "Pixelate" title, three controls (photo picker, block-size slider, Save PNG) and the pixelated photo on a canvas drawn with hard pixel edges. One accent, pink, and system fonts. It is not a card-and-panel app UI: there are no boxes, shadows or sections, and no light theme (`color-scheme: only dark`).

## Colors

All in `site/css/style.css` unless noted.

| Name | Hex | Role |
| --- | --- | --- |
| `--ground` | `#0b0b0b` | Page background |
| `--ink` | `#f5f5f5` | Text, focus ring, link hover |
| `--pink` | `#ff4fd8` | Title, links, buttons and the file-picker button, slider accent, skip link; favicon mark (`site/favicon.svg`) |
| `--ink-on-pink` | `#0b0b0b` | Text on pink buttons and on the skip link |
| `--ink-muted` | `#9a9a9a` | Disabled button fill |

Pink is the only color: the title, links and every control. Text is near-white; everything else is the black ground.

## Typography

One stack, `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` (`--font`). No web fonts load.

| Role | Size | Weight | Line height | Where |
| --- | --- | --- | --- | --- |
| Title | `clamp(3.5rem, 12vw, 9rem)` (`--size-title`) | 900 | 0.95 | `h1` on every page |
| Body, lede | 1.125rem (`--size-body`) | 400 | 1.5 | `html` |
| Labels | 1.125rem | 700 | 1.5 | `label` |
| Buttons | inherit | 700 | 1.5 | `button`, `::file-selector-button` |
| Slider value | inherit | 400, tabular numbers | 1.5 | `output` |
| Small (footer, file name, share buttons) | 1rem (`--size-small`) | 400 | 1.5 | `.page-footer`, `input[type="file"]` |
| Section headings (share, about) | 1.125rem | browser bold | 1.5 | `.share h2`, `.prose h2` |

## Layout

- Page width: content held to 1440px (`--page-max`) by padding, centered; at 2560px the column stays 1440px with black either side. Text capped at 70ch (`--measure`).
- Gutter: 1rem, 2rem from 48rem (768px) up.
- Spacing scale: 0.25, 0.5, 1, 1.5, 2, 3, 4rem (`--space-1` to `--space-7`).
- Header padding top 3rem; main padding top 2rem; footer 3rem top, 2rem bottom. Body is a flex column so the footer sits at the bottom of short pages.
- Controls: a wrapping flex row, bottom-aligned, gaps 1.5rem by 2rem. On a phone they stack. The slider is `min(20rem, 80vw)` wide.
- Canvas: fits the column, max 75svh tall, `image-rendering: pixelated`.

## Responsive behavior

- **Breakpoints**: one, `@media (min-width: 48rem)` (`site/css/style.css:25`), which widens the side gutter from 1rem to 2rem. Everything else is fluid: the title is `clamp(3.5rem, 12vw, 9rem)`, the controls row wraps (`flex-wrap`), and the slider is `min(20rem, 80vw)`.
- **Phone (390 px) and 320 px**: the file picker, slider and buttons wrap onto their own lines; the canvas shrinks to the column width (`max-width: 100%`, `height: auto`). No sideways scroll on the home, about or 404 page at 320, 390 or 1440 px (checked headless, 2026-12-08).
- **Wide (2560 px)**: header, main and footer pad to a 1440px column (`max(var(--gutter), calc((100% - 1440px) / 2))`), with the `#0b0b0b` ground either side; text stays at 70ch. The canvas is capped at 75svh tall, so a portrait photo doesn't push the controls off screen.
- **Canvas scaling**: the canvas backing store is the source photo's own size (`site/js/pixelate.js:33`), not the window or device pixel ratio; CSS shrinks it to fit, and `image-rendering: pixelated` keeps the blocks hard-edged at any scale.
- **Touch**: buttons, the file picker button, the slider and share links all have `min-height: 44px` (share links also `min-width: 44px`). No `(hover: hover)` or `(pointer: coarse)` rules; the only hover style is the link color. Inline text links in the lede, footer and about page are body text size.

## Shapes and depth

One radius, 0.5rem (`--radius`), on buttons and the file-picker button. No borders, no shadows. The canvas and photo have square corners.

## Components

**Buttons** (`site/css/style.css`; min height 44px, padding 0.5rem 1.5rem)

| Variant | Rest | Hover | Pressed | Keyboard focus | Disabled |
| --- | --- | --- | --- | --- | --- |
| `button` (Save PNG, Copy link) | Pink fill, near-black bold text | Not styled | Not styled | 3px `#f5f5f5` outline, 3px offset | Grey `#9a9a9a` fill, `not-allowed` cursor |
| File picker button (`::file-selector-button`) | Same as `button` | Not styled | Not styled | Focus ring on the input | Not styled |
| Share-row button | Same, at 1rem, padding 0.5rem 1rem | Not styled | Not styled | Same | n/a |

Save PNG starts disabled until a picture is drawn (`site/js/pixelate.js`).

**Slider** (`input[type="range"]`): native control tinted with `accent-color: #ff4fd8`, min height 44px; the label shows the live value ("Block size 24px").

**Links**: pink, underline offset 0.15em; hover turns them near-white; focus 3px near-white outline. Share links are min 44x44px.

**Skip link**: pink with near-black text, off screen until focused, then 0.5rem from the top.

**Status lines**: plain text, `role="status"`, reserved 1.5em high so messages don't shift the canvas.

## Motion

None. No transitions or animations in the CSS or JS; the canvas redraws as the slider moves.

## Do's and don'ts

No DECISIONS.md verdicts exist yet. Patterns the code holds to:

- Do keep pink `#ff4fd8` as the only accent, on `#0b0b0b`.
- Do keep pixels hard-edged: `image-rendering: pixelated` on the canvas, `crispEdges` in the favicon.
- Do keep tap targets at least 44px (buttons, slider, share links).
- Do keep the photo on the device; the copy says nothing is uploaded, so no design may add an upload step.
- Don't add boxes, cards or shadows around the tool.

## Example prompts

1. "Add a second slider to the `.controls` row in `site/index.html`: a `.control` with a bold label and a tabular-number `<output>`, `input[type="range"]` at `min(20rem, 80vw)` wide with `accent-color` pink `#ff4fd8`."
2. "Add a 'Reset' button next to Save PNG: pink `#ff4fd8` fill, `#0b0b0b` bold text, radius 0.5rem, min height 44px, grey `#9a9a9a` when disabled, 3px `#f5f5f5` focus outline."
3. "Add a short section to the about page using `.prose`: a 1.125rem heading and paragraphs capped at 70ch, pink links that turn `#f5f5f5` on hover."

## Known gaps

- Button hover and pressed states are not styled.
- The file picker's disabled state is not styled (it is never disabled).
- Nothing on the page animates, so there is no reduced-motion handling to describe.
