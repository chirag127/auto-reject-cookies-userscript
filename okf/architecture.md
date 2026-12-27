---
type: Architecture
description: Structure and runtime flow of auto-reject-cookies.user.js.
tags: [userscript, cookies, architecture]
generated: {by: claude-code, at: 2026-12-07}
verified: 2026-12-07
sources: ["auto-reject-cookies.user.js:1-17 (metadata)", "auto-reject-cookies.user.js:45-63 (SELECTORS, TEXT_PATTERNS)", "auto-reject-cookies.user.js:69-109 (isVisible, tryClick, retry loop)"]
---

# Architecture

The project is one file: `auto-reject-cookies.user.js`. It has no build step and no dependencies.

## Flow

1. The metadata block sets `@match *://*/*` and `@run-at document-idle`, with no `@noframes`.
2. Settings load from `GM_getValue`: `enabled` (default `true`) and `logHits` (default `false`).
3. Two menu commands toggle these settings with `GM_setValue`, then reload the page.
4. If `enabled` is false, the script stops.
5. A 500 ms interval is started, then `tryClick()` runs once immediately. If the immediate call clicks, retries are skipped entirely — a banner is clicked at most once per page load (user.js:101-105). Otherwise the interval runs up to 10 more times: 11 attempts in about 5 s.
6. The interval clears when an interval call succeeds or after 10 interval calls.

## Matching

- First pass: the `SELECTORS` list, in order (user.js:46-55): OneTrust `#onetrust-reject-all-handler`, then the generic `button[id*="reject" i]` fallback, then Cookiebot `#CybotCookiebotDialogBodyButtonDecline`, TrustArc `.call`, Osano `.osano-cm-denyAll`, Didomi `.didomi-continue-without-agreeing`, then `aria-label` matches for "reject" and "decline". Each selector uses `document.querySelector`, so only the first match per selector is checked for visibility.
- Second pass: text match on `button`, `[role="button"]` and `a` elements. Text must be 1 to 40 characters and match one of `TEXT_PATTERNS` (reject all, decline all, only necessary, reject non-essential).
- `isVisible()` requires a connected element at least 2x2 px, not `visibility: hidden`, not `display: none`, and not `pointer-events: none`.

## Limits

Queries run on `document` only, so no shadow root (open or closed) is searched. Each frame the manager injects into scans only its own document. See the README.
