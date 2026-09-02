# The Pledge

**Every byte of code that ships in a Sashfold binary is written in the Sashfold repository.**

## The boundary, drawn exactly

| Sashfold calls it platform | Because |
|---|---|
| OS system interfaces — Win32; AppKit through the Objective-C runtime; the Linux kernel and the display server's **wire protocols** | On each OS that interface *is* the machine. On Linux Sashfold links no GTK, Qt, SDL, libwayland or X libraries: Wayland is a protocol over a socket, spoken directly, the way HTTP is |
| The language runtime — libc, libstdc++ | Every program on the OS links it; below it is kernel ABI |
| OS-shipped TLS on Windows and macOS (SChannel, Network.framework) | It ships with, and is patched by, the OS. Linux has no OS TLS; there the TLS client is Sashfold's own |

Everything above that line is Sashfold's to write: HTML and CSS parsing, layout, text (font parsing *and* rasterization), every image and compression codec, HTTP and cookies, storage, devtools, the shells, and a JavaScript engine when there is one.

## What is exempt

- **Build tools.** The compiler, CMake and Ninja never ship.
- **Data is not code.** Unicode tables, conformance-test fixtures, your installed fonts and your root-certificate store are inputs that Sashfold's own code parses. Parsing the world's data is the job.

## Enforced, not promised

[`tools/pledge-check.sh`](https://github.com/codingncaffeine/Sashfold/blob/main/tools/pledge-check.sh) reads the built binary's import table and fails the build when anything outside the per-OS allowlist appears. The allowlists are `tools/pledge-allowlist-windows.txt`, `-linux.txt` and `-macos.txt`; on Windows the list is six OS libraries (kernel32, msvcrt, ws2_32, secur32, user32, gdi32), each of which arrived with the platform work that needs it. The language runtime is linked statically, so it never appears.

A companion check, [`tools/egress-check.sh`](https://github.com/codingncaffeine/Sashfold/blob/main/tools/egress-check.sh), keeps the network primitives behind one choke point: sockets are opened in one place, and every request goes through `fetch()`.

Both checks run in CI on every push, and `bash tools/buildall.sh` runs them locally after the two compiler lanes.

## Why it matters

Zero dependencies is also a security posture: there is no supply chain to compromise, no vendored library to fall behind, no ABI to drift. It also shapes the language choice — see [[Why C++]].
