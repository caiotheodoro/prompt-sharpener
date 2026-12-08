# Brand

The mark is the app's own icon, redrawn as paths. Nothing new was designed.

## Palette

| Role | Light ground `#ffffff` | Dark ground `#0d1117` |
|---|---|---|
| Loud: labels | `#111111` | `#fffff5` |
| Muted: the rough prompt | `#666660` | `#9a9a90` |
| Mass: field, review box | `#ecebe0` | `#212830` |
| Mid: row pills | `#b9b8ab` | `#4d5662` |
| Violet: the mark only | `#625893` (6.29:1) | `#948ac7` (6.06:1) |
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

`docs/assets/hero-light.svg`, `hero-dark.svg`, canvas `0 0 880 280`, three columns on one centre line. The shapes are the mark's own: the pill of its eyes and arms, the rounded square of its antennae. Words are Satoshi Medium at 28, outlined to paths. Both files share every shape; only the tones differ, and the dark caret is a little thinner. It is an illustration, not a measurement.

- Left: a pill-shaped text field holding `fix this` and a caret, in the muted tone. It is the rough prompt the README quotes.
- Middle: the mark at 5.5 px per grid unit. It is the only violet in the picture.
- Right: the review box with three rows on one left edge, `task`, `scope`, `constraints`, each followed by a pill. They are the first three of the five things the README says a sharpened prompt states. `scope` shares its baseline with `fix this`.

## Regenerate

No build step. The four files are static. Edit the paths to change them.
