# Security defaults

## What Sashfold will never do

No telemetry. No sponsored tiles. No default-search auction. No account requirement. No cloud AI. No feature-removal churn. Every setting lives in a human-readable file, and every feature can be turned off.

## What the shipped build does by default

| Default | What it means |
|---|---|
| **Third-party cookies blocked** | The cookie jar stores and sends a cookie only for the site you are on. A request a page makes to another site carries none of that other site's cookies and stores none. |
| **HTTPS-first** | A typed host is tried over `https` first. `http` is tried once, only when the connection itself fails — never after a certificate error. |
| **Certificate errors have no way through** | An expired, self-signed, wrong-host, untrusted-root or revoked certificate lands on an error page with no override, on purpose. The badssl.com matrix is refused. |
| **Referrer policy `strict-origin-when-cross-origin`** | A cross-site request tells the other site which origin you came from, never the full URL. |
| **No default search** | A typed non-URL opens an internal page. Nothing is sent to a search engine you did not choose. |
| **Downloads are never opened** | A download is saved under a fresh name in the Downloads folder and marked with the mark of the web (the NTFS `Zone.Identifier` stream, with the source and referrer URLs). Nothing runs. |
| **One network choke point** | Every request goes through one `fetch()`. [`tools/egress-check.sh`](https://github.com/codingncaffeine/Sashfold/blob/main/tools/egress-check.sh) fails CI if a socket is opened anywhere else. |
| **An honest user agent** | `Mozilla/5.0 (<platform>) Sashfold/<version>` — no build number, locale or hardware detail, the same for every user of a platform. See [[Networking]]. |

## Why zero dependencies is part of this

See [[The Pledge]]: nothing is vendored, so there is no supply chain; the OS-shipped TLS on Windows and macOS is patched by the OS; and the import table of every release binary is checked against an allowlist in CI.
