> Maintained in [chirag127/auto-reject-cookies-userscript](https://github.com/chirag127/auto-reject-cookies-userscript). [Install](https://raw.githubusercontent.com/chirag127/auto-reject-cookies-userscript/main/auto-reject-cookies.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# auto-reject-cookies

[⭐ Star this Repo ⭐](https://github.com/chirag127/auto-reject-cookies-userscript)

Auto-clicks the "reject all" button on cookie consent banners so you don't have to. Covers the major CMPs (OneTrust, Cookiebot, TrustArc, Osano, Didomi) plus generic `id*="reject"`, `aria-label` and text-content fallbacks for the long tail.

## Install

[Click here to install in Tampermonkey / Violentmonkey / ScriptCat](https://raw.githubusercontent.com/chirag127/auto-reject-cookies-userscript/main/auto-reject-cookies.user.js)

Updates arrive through the `@updateURL` metadata, but only when `@version` is bumped (currently `0.1.0`). A push without a version bump does not reach installed copies.

## Behavior

1. Page loads → at `document-idle` the script scans once for a reject-all button
2. It then retries every 500 ms, up to 10 more times (11 attempts, about 5 s), to catch banners mounted late (React/Vue/GTM injections)
3. On each attempt the first visible match wins and is clicked. A successful interval attempt stops the retries, but a success on the first (immediate) attempt does not, so a later attempt may click again if a match is still visible

## Run and test

No build and no dependencies. Check syntax with:

```sh
node --check auto-reject-cookies.user.js
```

To test, enable "Log hits to console" and open a site with a cookie banner. See [okf/commands.md](okf/commands.md).

## Settings

Settings are stored with `GM_setValue`: `enabled` (default on) and `logHits` (default off). Toggling one reloads the page. Open the Tampermonkey/Violentmonkey/ScriptCat menu (puzzle-piece icon → this script's name):

| Menu entry | What it does |
|---|---|
| `Auto-reject: ON/OFF` | Kill switch — turn off to see banners normally |
| `Log hits to console: ON/OFF` | Print which selector/text matched, for debugging |

To add a banner, edit `SELECTORS` or `TEXT_PATTERNS` in the script.

## Known limitations

- **Shadow-DOM banners** — the script only queries `document` and never walks into shadow roots, so banners inside any shadow root (open or closed) are missed.
- **Iframe banners** — there is no `@noframes`, so with `@match *://*/*` the manager injects the script into frames too and each frame runs its own scan [LIKELY; depends on the manager's frame settings]. The script does not reach from one frame into another.
- **False positives on `.call`** — the TrustArc selector `.call` matches any visible element with class `call`, not only buttons. It is checked on every attempt for the whole ~5 s window, and it ranks ahead of the Osano, Didomi and `aria-label` selectors, so a non-CMP `.call` element can win over a real reject button.

## Project layout

- `auto-reject-cookies.user.js`: the whole script.
- `okf/`: knowledge bundle (architecture, commands, decisions).
- `LICENSE`: MIT.

## License

MIT. See [LICENSE](LICENSE).
