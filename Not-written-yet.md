# Not written yet

What Sashfold cannot do, it does not do — nothing stands in for a missing feature except where this page says so. The list is honest and current; the dashboard's census on [[The Sashfold 100]] counts how often the live web asks for each.

## Scripting

Pages run their scripts ([[Scripting]]): the DOM, events, timers, promises and the event loop are written. What a page cannot do is what its bundle needs from the newer half of the language, below: a script that uses one of those features fails at parse time with a syntax error that names it, and the page stands as its markup alone. A growing share of sites answer a browser without their script with a bot challenge instead of the page.

The engine itself exists and runs scripts: a JavaScript engine of our own in `src/js` ([[Architecture]]), scored on test262 ([[Measurements]]). What it does not have yet, each of which is a syntax error that names itself rather than a silent misparse: the `v` regular-expression flag, lookbehind and property escapes. Modules are written — records, their linking and their evaluation, live bindings, the namespace object, dynamic `import()`, `import.meta` and top-level `await` (a module's body runs as an async function, and its importers wait for it) — and module scripts on the page run: fetched in CORS mode with the credentials the element asks for, held to a JavaScript type, deferred in document order with the classic `defer` scripts, an inline module keyed by its element with the document's URL as its base. Import maps are not written, so a bare specifier fails to resolve, and JSON and CSS modules are refused by type. Not written on the page side either: `WebSocket`, streams (`fetch` and `XMLHttpRequest` read a body whole), `URL.createObjectURL`, shadow trees, ranges and tree walkers, `document.write` after the parse, named access on the window, `MutationObserver` records.

## Styling

- **Pseudo-elements** other than `::before`, `::after` and `::first-letter` — `::first-line`, `::marker`, `::selection`, `::placeholder` — are parsed, and match nothing. A background, border or padding on a `::first-letter` waits on inline box painting, below.
- **`font-synthesis`** — a weight or a slant the face does not have is always synthesized, so `font-synthesis-weight: none` and `font-synthesis-style: none` change nothing.
- **`display: contents`** — the box is drawn rather than skipped.

## Layout

- **`margin-trim`** — the property is not read, so a container cannot drop the margins of the children that touch its own content edge. Now that the flow-relative properties are read, this is the one thing between the engine and the twenty-eight tests in `css-box/margin-trim`, which until then were matching a reference that had no margins either.
- **Tables** — `empty-cells: hide`; `visibility: collapse` on rows and columns; percentage heights of rows and cells. In the collapsing border model a line whose winner changes along a spanning box's edge is drawn at the widest of them rather than segment by segment.
- **Grid** — `subgrid` and `grid-lanes` (masonry) are passed over (a `subgrid` track list is none); items share a baseline down a row but not across a column, so `justify-self: baseline` is `start`. The content keywords are read as a `width`, a `min-width`, a `max-width` and a `flex-basis`, but not as a height — a block's min-content and max-content heights are its content height, which is what `auto` already gives it — and `fit-content(<length>)` as a size property is not read (the grid track function of that name is).
- **Multi-column layout**, `text-overflow`, `overflow-wrap`; `justify` stretches the spaces a line was broken at, so text kept whole by `white-space: pre-wrap` — which holds its spaces inside a word — does not stretch, and the only word separator it stretches is the ordinary space, not the no-break space or the Ethiopic, Aegean, Ugaritic and Phoenician ones; `text-justify` is read but the only method written is the one between words, so `inter-character` behaves as `inter-word`; and `text-indent` reads no `each-line` or `hanging`. `text-transform` uses the SIMPLE case mappings, so sharp s stays sharp s rather than becoming SS, the Turkish dotted i and the Greek final sigma are not decided by language or neighbour, and `full-width` and `full-size-kana` are not written; `capitalize` finds word starts within one text node, so a word split across an inline box is capitalized twice.
- **Writing modes and bidi** — `writing-mode` is read, and a page or a box that asks for `vertical-rl`, `vertical-lr`, `sideways-rl` or `sideways-lr` is laid out sideways: its lines stack across the page, its text runs down it, and every glyph of a horizontal script turns a quarter circle. A box whose mode is not the one around it starts an orthogonal flow, laid out in a frame of its own and turned back into the page when it is done; the room its lines have is its own extent along the outer block axis, or where that is not settled, the initial containing block's. `direction` and the `dir` attribute settle which end of the line a block's content starts at and what `start` and `end` mean, and `dir="auto"` and `unicode-bidi: plaintext` find that direction in the text itself — and the bidirectional algorithm reorders the text: a line's entries are drawn in the order rules L1 and L2 give them, a run that reads right to left has its characters reversed and its brackets mirrored (L4), and `unicode-bidi`'s `embed`, `isolate` and `bidi-override` open the levels they name. A flex container's two axes, a grid's columns and a table's columns all read the way their direction says, and so does the overflow edge, the indent, the room a width leaves over, and where a box out of the flow stands when it writes no offsets of its own.

  What is left: an inline box whose content changes direction inside it is drawn as one box around all of it rather than in the several pieces the specification asks for; `isolate-override` opens the isolate but not the override; there is no shaping, so Arabic letters do not join and a combining mark inside a reversed run lands on the wrong side of its base; `<bdo>` and `<bdi>` have no user-agent rules of their own yet; `text-orientation` is read but does nothing, and `text-combine-upright` is not written. An orthogonal flow's baseline is dropped rather than synthesized.
- **Flexbox** — baseline alignment is `flex-start`.
- **Positioning** — fixed boxes do not yet move with the shell's scroll. An inline box that the flow broke around a block child fades that block with it, but each such block is its own group rather than all of them and the box's lines being one, which shows only where two of them overlap.
- **Inline boxes** — an empty one contributes no height of its own to the line box, and `box-decoration-break: clone` draws as `slice`.
- **List markers** — `list-style-image`; and an inside marker leads the item’s own first line only, so a list item whose content is blocks keeps its marker outside.
- **Percentage heights** of a box whose containing block has no definite height stay auto, as the specification says.

## Painting

- Shadows, outlines, filters, clip paths, masks; `border-image` in all its parts.
- Of rounded corners: a positioned descendant of a box that rounds its corners is held to that box's rectangle rather than its curve, and a table row's or column's background under its cells is square.
- Of backgrounds: `background-attachment` (every layer scrolls with the page), `background-clip: text` and `border-area`, three- and four-value and negative-percentage positions, and a row's or column's background in the collapsing border model.
- Rotations, scales and skews (translations are drawn).
- `opacity` between zero and one paints as if opaque (zero hides; group compositing is unwritten).
- Border styles other than solid draw solid.
- Font hinting; color emoji (emoji are drawn as boxes until a color font format is read).

## Media

- Web fonts in WOFF and WOFF2 (TrueType and CFF `@font-face` sources load); CFF2 (the variable-font form) is not read.
- Animated GIF (the first frame shows), WebP, AVIF.
- Of SVG ([[Painting and text]] has what is drawn): markers, patterns, masks, filters, `foreignObject`, text on a path, `textLength`, the `switch` conditions (every child is drawn), animation and scripting inside a picture, a `<image>` fetched from the network (a `data:` URL draws), an `href` to another document; a group's opacity fades each shape on its own rather than the group as one, which shows only where two of its shapes overlap; text and pictures are drawn level whatever the transform turns; the CSS `transform` and `clip-path` properties on SVG elements (the attributes are read); `vector-effect`, `paint-order`, `shape-rendering`.
- Audio and video.

## Networking and the shell

- The macOS window and TLS, so the window and `https` pages are Windows and Linux today. On Linux the TLS client checks only the leaf's revocation list and no OCSP, and it has no session resumption, so every connection to a host pays a full handshake; the frame the shell draws on a compositor without server-side decorations (GNOME) has no shadow and no title text of its own; a touchscreen taps and scrolls but does not pinch or select, and an input method composes at the caret but is given no surrounding text to edit.
- POST forms (a form that posts says so); file inputs are drawn only; `required`/`pattern` validation; a select's dropdown (keyboard only).
- HTTP/2, socket timeouts (a hung server hangs a load), parallel subresource loads (they load one after another on kept connections).
- Profiles, bookmarks, a settings page; of session restore, the pages a session's tabs were on are fetched again rather than kept, so a form's typed values and a page's script state do not come back, and a session is one file per profile, never several windows.
- Of Content Security Policy: `securitypolicyviolation` events and the reports `report-uri` and `report-to` name (the directives are read; a violation is a console line and nothing leaves the machine); `base-uri` and `frame-ancestors` (no `<base>` resolution and no frames to be an ancestor of); `frame-src`, `object-src`, `media-src`, `worker-src` and `manifest-src` are matched but nothing of theirs is fetched yet; a `sandbox` directive's flags beyond `allow-scripts` and `allow-forms` (the origin stays the page's); `upgrade-insecure-requests` for navigations (subresources are upgraded); a hash source matching an external script by its `integrity`; the `nonce` attribute's value stays readable from the tree.
- Of content blocking: regular-expression rules and the `csp`, `redirect`, `removeparam` options; the procedural (`#?#`, `:has-text()` and kin), style-injecting (`#$#`), snippet and scriptlet cosmetic forms; an element-hiding rule for an id or class a script adds after the page loaded (the sheet is composed from what the page has when its styles are gathered). Lists are read at start, not refreshed.
- The tab strip's open, close and hover transitions: the theme's timings are parsed, not yet consumed.
