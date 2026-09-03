# Not written yet

What Sashfold cannot do, it does not do — nothing stands in for a missing feature except where this page says so. The list is honest and current; the dashboard's census on [[The Sashfold 100]] counts how often the live web asks for each.

## Scripting

No JavaScript. Pages that build themselves with scripts arrive blank, cookie banners stay, menus do not toggle. Tests that wait on scripts count as failures.

## Layout

- **Tables** — `empty-cells: hide`; `visibility: collapse` on rows and columns; percentage heights of rows and cells. In the collapsing border model a line whose winner changes along a spanning box's edge is drawn at the widest of them rather than segment by segment.
- **Grid** — `subgrid` and `grid-lanes` (masonry) are passed over (a `subgrid` track list is none); baseline alignment of items is `start`; an absolutely positioned child is placed in the container's padding box, not in the grid area its lines name; `min-content`, `max-content` and `fit-content` as a width or height are not read.
- **Multi-column layout**, `text-indent`, `letter-spacing`, `word-spacing`, `text-transform`, `text-overflow`, `overflow-wrap`.
- **Writing modes, direction and bidi** — right-to-left pages are shown left-to-right.
- **Flexbox** — auto margins on items are zero (no centering, no stretch prevention); baseline alignment is `flex-start`; `flex-basis: content`.
- **Positioning** — `position: sticky` stays put; fixed boxes do not yet move with the shell's scroll; `overflow: auto` and `scroll` are not scroll containers.
- **Inline boxes** — a span's own background, border and padding are not painted, and do not take room on the line.
- **Counters** in `content`, `list-style-image`, list marker placement per specification.
- **Percentage heights** of a box whose containing block has no definite height stay auto, as the specification says.

## Painting

- Shadows, outlines, filters, clip paths, masks.
- Of rounded corners: a positioned descendant of a box that rounds its corners is held to that box's rectangle rather than its curve, and a table row's or column's background under its cells is square.
- Of backgrounds: `background-repeat: space` and `round` (they tile plainly), `background-attachment`, `background-clip: text`, a root element's background image reaching the canvas (its color does).
- Rotations, scales and skews (translations are drawn).
- `opacity` between zero and one paints as if opaque (zero hides; group compositing is unwritten).
- Border styles other than solid draw solid.
- Font hinting; color emoji (emoji are drawn as boxes until a color font format is read).

## Media

- Web fonts in WOFF and WOFF2 (TrueType `@font-face` sources load); CFF-flavored OpenType is declined.
- Animated GIF (the first frame shows), WebP, AVIF, SVG.
- Audio and video.

## Networking and the shell

- TLS on Linux and macOS, so `https` pages load on Windows only; windows on Linux and macOS.
- POST forms (a form that posts says so); file inputs are drawn only; `required`/`pattern` validation; a select's dropdown (keyboard only).
- HTTP/2, socket timeouts (a hung server hangs a load), parallel subresource loads (they load one after another on kept connections).
- Session restore, profiles, bookmarks, content blocking, a settings page.
