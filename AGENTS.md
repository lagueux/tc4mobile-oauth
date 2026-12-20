# tc4mobile-oauth — Agent Guide

## Purpose & Architecture
- Public, single-file static OAuth redirect bounce page for the `tc4mobile` iOS app, served via GitHub Pages from `main` (`/`) at `https://lagueux.github.io/tc4mobile-oauth/`.
- Box's OAuth console requires an `https://` (or `localhost`) redirect URI when a custom URL scheme is not accepted. `index.html` immediately forwards `window.location.search` and `window.location.hash` untouched to `tc4mobile://oauth/box`, which `tc4mobile` receives via `ASWebAuthenticationSession`, and populates a manual fallback link (`#open`) on `DOMContentLoaded`.
- Top-level files:
  - `index.html` — self-contained static HTML/CSS/JS redirect page (no dependencies, no storage, no network calls).
  - `README.md` — repository overview and live GitHub Pages URL.

## Project Tracking & Specs
- Product specifications and issue tracking live in the project's private internal binder and project board (intentionally omitted as URLs/names here because this repository's `main` root is published directly over HTTPS via GitHub Pages).

## Commands (Deterministic Verification)
- Setup: None required (no build step, package manager, or runtime dependencies).
- Build / Deploy: Automatic via GitHub Pages (`pages-build-deployment`) on merge to `main`.
- Local preview:
  ```sh
  python3 -m http.server 8000
  ```
  Then inspect `http://localhost:8000/?code=test&state=123` to verify the redirect target (`tc4mobile://oauth/box?code=test&state=123`) and fallback `#open` link.
- Preflight checks:
  - Confirm `index.html` contains no secrets, no external scripts/stylesheets, no storage APIs, and preserves `<meta name="robots" content="noindex">`.
  - Validate `orca.yaml` syntax if modified:
    ```sh
    ruby -ryaml -e 'YAML.safe_load_file("orca.yaml")'
    ```

## Hard Invariants (Never Violate)
- **No AI attribution lines** anywhere — commits, PR titles, PR bodies, code, or docs (no co-author trailers or tool-generation notices).
- **Squash-merge only** into `main`.
- **Red -> Green regression test on bug fixes** — reproduce and verify the failing behavior before applying a fix, and confirm the verified fix passes afterward.
- **Never commit secrets** — this is a public repository served live on GitHub Pages. Never add OAuth client credentials, tokens, or sensitive configuration values.
- **Public web-root hygiene** — because GitHub Pages publishes `main` (`/`) directly over HTTPS, never include private URLs, private repository or board names, internal links, internal hostnames, or local machine paths in any tracked file.
- **Never run `git clean -x` or `git clean -X`**.
- **Zero storage and zero exfiltration in `index.html`** — the bounce page must remain a self-contained static HTML page that forwards query and hash parameters untouched to `tc4mobile://oauth/box` without third-party scripts, analytics, external requests, cookies, `localStorage`, or `sessionStorage`.
- **Preserve fallback link and `noindex`** — keep `<meta name="robots" content="noindex">` and keep the manual fallback link (`id="open"`) updated with the full redirect target.
