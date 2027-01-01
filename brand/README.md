# SS monogram

The personal mark of `seilbekskindirov.dev`. It is the logo of the Google Workspace
organisation and the profile picture of `info@seilbekskindirov.dev`. The site does not use
these files; nothing here is copied into `build/`.

## Design

- Mark: two monoline `S` strokes, interlocked with a vertical offset. Where the lower-right `S`
  crosses the upper-left one, the upper-left one has a gap.
- `S` stroke: `M24 4 H10 a6 6 0 0 0 -6 6 v4 a6 6 0 0 0 6 6 h8 a6 6 0 0 1 6 6 v4 a6 6 0 0 1 -6 6 H4`,
  width 7, round caps and joins. Upper-left `S` at `translate(26 23)`, lower-right at
  `translate(46 37)` in a 100 x 100 box. The gap is the lower-right stroke at width 15.
- `dev` plate: a filled rounded rectangle with `dev` cut through it.
- Type: JetBrains Mono Bold (`web/fonts/jetbrains-mono-700.woff2`), outlined to paths. No SVG
  depends on an installed font.
- Colours: monochrome, `#111111` and `#FFFFFF`.
- Outlined variant: white copies under the dark shapes. The `S` strokes are 13 wide in the mark
  (12 in the logotype), the plate is 2.5 larger on each side (2 in the logotype), and the
  logotype text has a white stroke of 3. The gap in the upper-left `S` and the `dev` cut show
  the white layer.

## Files

| File | Content | Use |
|---|---|---|
| `source/ss-mark-light.svg` | Mark and `dev` plate, black on a white square | Profile picture source |
| `source/ss-mark-dark.svg` | Mark and `dev` plate, white on a black square | Profile picture source |
| `source/ss-mark-black.svg`, `source/ss-mark-white.svg` | Mark and `dev` plate, transparent background | Other backgrounds |
| `source/ss-logotype-black.svg`, `source/ss-logotype-white.svg` | Mark, `seilbekskindirov`, `dev` plate; 320 x 132, transparent | Organisation logo source |
| `source/ss-mark-outlined.svg` | Mark and `dev` plate, `#111111` with a white outline, transparent background | Outlined profile picture source |
| `source/ss-logotype-outlined.svg` | Logotype, `#111111` with a white outline; 320 x 132, transparent | Outlined organisation logo source |
| `export/ss-avatar-light-512.png`, `export/ss-avatar-dark-512.png` | 512 x 512, opaque | Google account profile picture (shown in a circle) |
| `export/ss-avatar-outlined-512.png` | 512 x 512, transparent | Profile picture on any background |
| `export/ss-logotype-black-320x132.png`, `export/ss-logotype-white-320x132.png`, `export/ss-logotype-outlined-320x132.png` | 320 x 132, transparent | Admin console > Account > Account settings > Personalization (maximum 320 x 132) |

The PNG files were rendered from the SVG files with headless Google Chrome at 1x.
