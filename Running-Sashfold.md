# Running Sashfold

## The window

```
sashfold                          # the browser window, on about:sashfold
sashfold https://example.org/     # opened on a page
```

The window is written for Windows today. Every color, size and timing of its chrome comes from `themes/default.json` (see [[Themes]]); the file is looked for beside the executable, then in its parent directory, and it reloads while the window is open.

| Option | Meaning |
|---|---|
| `--theme <file.json>` | Use another theme file |
| `--downloads <dir>` | Where downloads are saved (the window defaults to your Downloads folder) |
| `--fonts system\|builtin` | Use the machine's fonts, or the built-in face alone (system is the default everywhere except `--script`) |
| `--add-font <file.ttf>` | Install a font file for the page as if the machine had it. Repeatable, and applied after `--fonts`, so `--fonts builtin --add-font X.ttf` gives the page exactly that face and the built-in one. A file with no outlined face stops the run rather than laying the page out in some other font quietly. This is how a render is taken in the same font a test is scored in |

## Headless modes

Every mode below runs without a window, on every OS the engine builds on.

### `--render` — a page to a PNG

```
sashfold --render page.html -o out.png [--width N] [--height N]
```

Lays the page out (a local file or a live URL, through the same session logic as the window — stylesheets, images and fonts included) and writes the picture. A load that fails renders the page the window would show: the error page, or the certificate page.

| Flag | Meaning |
|---|---|
| `--width N`, `--height N` | The viewport (800×720 by default) |
| `--max-height N` | Cap the picture's height |
| `--thumbnail small.png [--thumbnail-width N]` | Also write the viewport's top, scaled down |
| `--report out.json` | Write a JSON account of the load: status, final URL, title, timings per stage, page height, text runs, stylesheets, pictures and fonts with their failures, connections, and what the page's stylesheets ask for that the engine does not do |
| `--dump-layout` | Print every laid-out box and text run with its position, size and baseline — the instrument for a layout question |

### `--bench` — where the time goes

```
sashfold --bench page.html [--runs N] [--width N]
```

Times parse, stylesheets, style, layout and paint over several runs, prints rule and image counts, and a network line (page, sheets and images on the first run; connections opened, reused and retried).

### `--script` — drive the shell from a text file

```
sashfold --script tests/shell/live.script [--update-goldens] [--width N] [--height N]
```

Replays commands against the shell and checks its assertions; this is how the shell is tested in CI. The command reference is on [[Scripting the shell]].

### Other modes

| Mode | Does |
|---|---|
| `--fetch <url>` | Print the response head, through the same fetch choke point the browser uses |
| `--dump-dom <file.html>` | Parse the file and print the document tree |
| `--font-info <file.ttf\|file.ttc>` | Describe a font file as the TrueType reader sees it |
| `--font-list` | List the fonts the font manager catalogued, and how long the scan took |
| `--font-sampler <out.png> [--font <file.ttf>]` | Draw a QA sheet of a face (Sashfold Mono by default) |
| `--smoke [-o out.png]` | Render the painter's smoke scene |

## The Sashfold 100 and the WPT runner

```
bash tools/sashfold100.sh build/sashfold out/          # render the hundred and write the dashboard into out/
bash tools/wpt-fetch.sh                                # fetch the Web Platform Tests checkout, then:
build/tests/wpt_reftest wpt tests/wpt/directories.txt tests/wpt/passing.txt
```

See [[The Sashfold 100]] and [[Testing]] for what each does and their flags.
