# Brand

The mark is the app's own icon, redrawn as paths. Nothing new was designed.

## Palette

| Role | Light ground `#ffffff` | Dark ground `#0d1117` |
|---|---|---|
| Ink | `#111111` | `#fffff5` |
| Muted | `#666660` | `#9a9a90` |
| Violet: mark, hero squares | `#625893` (6.29:1) | `#948ac7` (6.06:1) |
| Eyes | `#402a31` | cut out, the ground shows through |

Flat fills only. `#625893` is the colour of the pixels in `fav.svg`. The dark value keeps its hue and is lighter, because `#625893` is 3.01:1 on the dark ground.

## Mark

`docs/assets/mark-light.svg`, `mark-dark.svg`. A redraw of `fav.svg`, the icon the app ships in `src-tauri/icons/`.

- `fav.svg` is a 512 px PNG wrapped in an SVG pattern. The mark files hold the same outline as paths on a 32 grid, cropped to `viewBox="2 3 28 26.03"`.
- In `fav.svg` the outline is drawn about 1.10 times larger, centred in the 512 box. Laid over those pixels at that scale, the paths differ only in the anti-aliased edge.
- The shape is the flat "alien monster" glyph of Microsoft Fluent Emoji, which is MIT licensed.
- Light file: body `#625893`, eyes `#402a31`, as in `fav.svg`. Dark file: one lighter violet, and the eyes are holes cut with the even-odd rule, so they stay darker than the body.
- No letters. For one colour, use the dark file's single path.

`fav.svg`, `fav.ico` and `src-tauri/icons/` are unchanged. The app build reads those icons, not the files here.

## Hero

`docs/assets/hero-light.svg`, `hero-dark.svg`, canvas `0 0 1200 400`. It uses the mark's own parts: the pill of its eyes and arms, and the rounded square of its antennae.

- Left: fifteen muted pills, 16 high, with no shared edge or baseline. The rough prompt.
- Middle: the mark at 8 px per grid unit.
- Right: five rows on one left edge, each a violet square and an ink pill. Five, because the README lists five things a sharpened prompt states: task, scope, constraints, output format, success criteria.

It is an illustration, not a measurement.

## Regenerate

No build step. The four files are static. Edit the paths to change them.
