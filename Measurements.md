# Measurements

Public yardsticks, scored by Sashfold itself. Most are enforced in CI; the scripted WPT tests and the WebGL conformance pages are run locally before a change that touches them is pushed.

| Yardstick | Score |
|---|---|
| html5lib tokenizer | **7032 / 7032** (100%) |
| html5lib tree construction | **1784 / 1784** (100%) |
| WPT URL parsing (`urltestdata`) | **893 / 893** (100%) |
| Unicode bidi (`BidiCharacterTest`) | **91,707 / 91,707** (100%) |
| Unicode bidi (`BidiTest`) | **770,241 / 770,241** (100%) |
| Unicode line breaking (`LineBreakTest`) | **16,672 / 16,672** (100%) |
| WPT reference and crash tests | **18659 / 24842** (75.1%) |
| WPT testharness tests, by subtest | **424007 / 489684** (86.6%) |
| WPT accessibility API tests, over AT-SPI2 | **688 / 752** (91.5%): 110 of the 111 `core-aam` tests that run on Linux, and 578 of the 641 steps of the manual tests |
| Text shaping, against HarfBuzz run on the same fonts and text | identical glyphs, clusters and positions on **579,218 / 579,408** test strings (Latin, Greek, Cyrillic, Arabic, Hebrew, Thai, Lao, Korean), and on **100%** of 6,000 words of real text per font for the nine Indic scripts (26 fonts), Sinhala, Khmer, Shan, Mon, Tibetan, Javanese, N'Ko, Meitei Mayek and Tifinagh (Burmese: 100% and 99.97% on its two fonts) |
| H.264, the ITU-T H.264.1 conformance streams | **127** streams decoded sample for sample (8-bit and 10-bit, 4:2:0 and 4:2:2, progressive and interlaced), and 48 clips identical to ffmpeg's output |
| test262, the ECMAScript conformance suite | **42455 / 45860** (92.6%) |
| The WebAssembly specification's test suite, by assertion | **66322 / 66330** (99.99%) |
| Acid1 | Renders as its reference, font rasterization aside |
| The Sashfold 100 | Rendered nightly by the Windows build and by the Linux build, published at [sashfold.com/sashfold100](https://sashfold.com/sashfold100/) and [sashfold100/linux](https://sashfold.com/sashfold100/linux/) |

## The WPT reference and crash tests

The Web Platform Tests' *reference tests* are the tests that need no scripting: a test page and a reference page must render to the same pixels. Sashfold scores forty-seven directories (`css/CSS2`, `css/css-backgrounds`, `css/css-box`, `css/css-cascade`, `css/css-color`, `css/css-display`, `css/css-flexbox`, `css/css-fonts`, `css/css-grid`, `css/css-overflow`, `css/css-position`, `css/css-syntax`, `css/css-text`, `css/css-values`, `css/selectors`, `css/css-variables`, `css/css-writing-modes`, `html/rendering`, `html/canvas/element`, `css/css-nesting`, `css/css-conditional`, `css/css-text-decor`, `css/css-transforms`, `css/css-masking`, `css/css-multicol`, `css/css-sizing`, `css/css-tables`, `css/css-lists`, `css/css-images`, `css/css-ui`, `css/css-contain`, `css/css-inline`, `css/css-pseudo`, `css/css-align`, `css/css-scroll-snap`, `css/css-counter-styles`, `css/css-shapes`, `css/css-break`, `css/css-content`, `css/css-ruby`, `css/filter-effects`, `css/compositing`, `css/css-anchor-position`, `css/css-overscroll-behavior`, `css/css-properties-values-api`, `scroll-animations`, `svg`) — every test and every reference rendered headless by Sashfold at the suite's 800×600 viewport, compared by the suite's own rules: pixel-identical unless the test declares a fuzziness allowance, references chained the way wptrunner chains them.

The same run scores the suite's *crash tests* under those directories. Each one is a page that once crashed a browser. It is loaded in a process of its own, and it passes when Sashfold runs its scripts, lays it out and paints it without crashing or hanging; 1,041 of the 1,049 pass.

- The per-directory table is at [sashfold.com/wpt.html](https://sashfold.com/wpt.html), regenerated with every change.

## The WPT testharness tests

The suite's *scripted* tests: each file a page that loads `testharness.js` and asserts, subtest by subtest, what the DOM, the window and the event loop do. Sashfold scores one hundred and seven directories — `dom/nodes`, `dom/events`, `dom/ranges`, `dom/traversal`, `html/browsers/the-window-object`, `html/browsers/windows`, `html/browsers/origin`, `html/semantics/embedded-content/the-iframe-element`, `html/semantics/embedded-content/the-object-element`, `html/semantics/embedded-content/the-embed-element`, `html/semantics/embedded-content/the-frame-element`, `html/webappapis/scripting`, `html/webappapis/structured-clone`, `html/webappapis/timers`, `html/webappapis/microtask-queuing`, `html/infrastructure`, `html/syntax/parsing`, `url`, `custom-elements`, `shadow-dom`, `dom/abort`, `dom/collections`, `dom/lists`, `css/cssom`, `html/dom`, `html/webappapis/dynamic-markup-insertion`, `css/css-conditional`, `css/css-fonts/parsing`, `css/css-display`, `IndexedDB`, `html/canvas/element`, `media-source`, `encrypted-media`, `html/semantics/embedded-content/media-elements`, `html/semantics/embedded-content/the-video-element`, `html/semantics/embedded-content/the-audio-element`, `html/user-activation`, `picture-in-picture`, `media-capabilities`, `mediasession`, `storage`, `permissions`, `geolocation`, `mediacapture-streams`, `screen-wake-lock`, `credential-management`, `badging`, `web-share`, `gamepad`, `trusted-types`, `user-timing`, `performance-timeline`, `hr-time`, `css/css-nesting`, `css/css-cascade`, `streams`, `encoding/streams`, `web-animations`, `css/css-animations`, `css/css-transitions`, `css/css-easing`, `css/css-backgrounds`, `css/css-text-decor`, `WebCryptoAPI`, `FileAPI`, `svg`, `css/cssom-view`, `html/semantics/forms`, `html/semantics/embedded-content/the-img-element`, `navigation-timing`, `resize-observer`, `webmessaging/broadcastchannel`, `css/css-font-loading`, `selection`, `editing`, `input-events`, `css/css-transforms`, `accname`, `wai-aria`, `html-aam`, `core-aam`, `dpub-aam`, `graphics-aam`, `svg-aam`, `html/interaction/focus`, `html/semantics/interactive-elements`, `uievents`, `webauthn`, `css/css-masking/parsing`, `css/css-multicol`, `css/css-sizing`, `css/css-tables`, `css/css-lists`, `css/css-images`, `css/css-ui`, `css/css-contain`, `css/css-inline`, `css/css-pseudo`, `css/css-align`, `css/css-scroll-snap`, `css/css-counter-styles`, `css/css-shapes`, `css/css-break`, `css/css-content`, `css/css-ruby`, `css/filter-effects`, `css/compositing` — every test loaded by Sashfold itself from the suite's own files, its scripts run and its event loop pumped until the harness reports; the verdicts are the harness's own. The unit counted is the subtest, as the suite's dashboards count them; a file whose harness never reports contributes none, and the table says how many did. Every host of the suite is served from the same checkout, nothing touches the network, and no server-side handler runs. [[Testing]] has the runner.

Nine of those directories were added deliberately in September 2026, after a score of 89.2% over the other eighteen turned out to measure what the engine had already built rather than what the web needs: the honest figure over the wider list began at 78.7%, and the difference is the work the earlier number could not see. The suite's `interfaces/` tree — the Web IDL of every specification, which its own idlharness tests read — is fetched with it. Those idlharness tests did not run at all until the end of that month: the suite's server serves the IDL parser they load under a name of its own, and the runner looked for a file of that name. With the name answered, 8,179 more subtests run, and the score over the wider count went from 84.8% to 84.0% while 5,496 more subtests passed. `encoding/` is deliberately left out: its legacy multi-byte tests generate about twenty-three thousand subtests each, one per code point, and they would outweigh everything else in a report that ranks causes by the subtests they block.

- The per-directory table is at [sashfold.com/wpt-harness.html](https://sashfold.com/wpt-harness.html), regenerated with every change.
- The total grows as more of a file runs: the range tests stopped in their shared setup until CDATA sections and ranges were written, and with them the total went from 26,275 subtests to 74,294.
- `tests/wpt/passing.txt` names every passing test; CI fails when a listed test stops passing.
- The checkout is fetched at a pinned revision by `tools/wpt-fetch.sh`; nothing of it is vendored.
- Tests that wait on scripts count as failures, as they do on wpt.fyi. What the engine cannot do, it does not score.

## The WPT accessibility API tests

Some of the suite's accessibility tests don't run inside the page. They read the browser from the outside, the way a screen reader does, through the platform's accessibility API, which on Linux is AT-SPI2. `core-aam/aamtests` holds the ones the suite's dashboards score, written in Python for pytest. The `manual` folders of `core-aam`, `wai-aria`, `accname` and `dpub-aam` list, step by step, the role, states, object attributes, relations and events each of their pages should produce in AT-SPI2.

`tools/wpt-aam.sh` runs both. It starts a session bus, an accessibility bus and the AT-SPI2 registry of its own, runs one Sashfold with no window that serves its accessibility tree on that bus, and runs the tests with pytest against the system's libatspi. The suite's test files and its AT-SPI2 wrapper run unchanged. In place of the WebDriver session the suite's own runner uses, the script steers the browser through its script runner (`--script`), which opens each page and runs any script a step needs. The manual steps are checked by `tools/wpt-aam/atta_manual.py`, which does for each step what the suite's `ATTAcomm.js` does: it changes the attribute or moves the focus the step names, then reads the tree and the events that followed.

- `tests/wpt/aam-passing.txt` names every passing test and step; CI fails when one stops passing.
- The one `core-aam` test left, `role/form.py`, misspells `aria-label`, so its form has no name and is not a landmark. Chrome and Firefox fail it as well.
- Some manual steps contradict each other or describe older versions of ARIA. One example is whether a table's row count is the author's `aria-rowcount` or the number of rows the table has. Where they disagree, Sashfold follows Core-AAM, and the other steps fail.

## test262

[test262](https://github.com/tc39/test262) is the ECMAScript conformance suite. Sashfold scores every test under the directories `tests/test262/directories.txt` names — the language chapters, the built-in library from AggregateError to encodeURIComponent, and Annex B — 41,791 tests over 86 directories, run the way the suite's own instructions say: the harness first, then the test, once as sloppy code and once as strict unless the test says otherwise, each in a fresh realm on a sixty-second deadline.

- The per-directory table is at [sashfold.com/test262.html](https://sashfold.com/test262.html), regenerated with every change.
- `tests/test262/passing.txt` names every passing test; CI fails when a listed test stops passing.
- The checkout is fetched at a pinned revision by `tools/test262-fetch.sh`; nothing of it is vendored.
- Two rules of our own: every test under a listed directory counts, modules and async included; and a test that expects a syntax error scores only when the engine raised a real one, never when it declined a feature it does not have. Most of what fails today is the regular-expression forms the engine declines with an error that names them (lookbehind, property escapes, the `v` flag: the RegExp directories), the newest `import` syntax, and an `await` or `yield` inside a class heritage or a computed key.

## The WebAssembly test suite

The [WebAssembly specification's test suite](https://github.com/WebAssembly/testsuite) is a set of scripts in the text format: modules, the values their functions must return, the traps they must raise, and the modules that must be refused as malformed or invalid. Sashfold reads the scripts with a text-format parser of its own (a test tool; a browser never accepts the text format) and runs every command on its engine.

- The scored scripts are listed in `tests/wasm-spec/files.txt`: the whole suite at the pinned revision, the legacy exception instructions, and the threads, wide-arithmetic and custom-page-sizes proposals.
- `tests/wasm-spec/passing.txt` names every passing assertion by file and line; CI fails when one stops passing, and runs the suite a second time with a collection at every allocation.
- The checkout is fetched at a pinned revision by `tools/wasm-testsuite-fetch.sh`; nothing of it is vendored.
- The 8 assertions that fail are in the threads proposal's old copies of `imports.wast` and `memory.wast`, which still expect a second memory or table to be refused; WebAssembly 3.0 allows them, and the engine follows 3.0.

## Acid1

The CSS1 box, float and clear test renders at its reference's width as the W3C's reference rendering shows it — the same boxes in the same places — with the differences a bitmap font of 1998 leaves against grayscale anti-aliasing today. The live shell script opens it and asserts its texts line by line.

## Timings

`sashfold --bench <page>` times parse, stylesheets, style, layout and paint over several runs. On this project's reference machine, Wikipedia's "Web browser" article (415 KB, 14 stylesheets, some 900 rules, at 800 px) parses in about 8 ms, resolves its style in about 13 ms, lays out in a few milliseconds and paints its viewport in about one; the whole page, pictures included, arrives in about a second over 3 connections opened and 14 reused.
