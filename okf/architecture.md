---
type: Architecture
description: Structure and runtime flow of auto-reject-cookies.user.js.
tags: [userscript, cookies, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The project is one file: `auto-reject-cookies.user.js`. It has no build step and no dependencies.

## Flow

1. The metadata block sets `@match *://*/*` and `@run-at document-idle`.
2. Settings load from `GM_getValue`: `enabled` (default `true`) and `logHits` (default `false`).
3. Two menu commands toggle these settings with `GM_setValue`, then reload the page.
4. If `enabled` is false, the script stops.
5. `tryClick()` runs once at once, then every 500 ms, up to 10 attempts (5 s).
6. It stops at the first successful click.

## Matching

- First pass: the `SELECTORS` list, in order. Vendor selectors come first (OneTrust, Cookiebot, TrustArc `.call`, Osano, Didomi), then `id`/`aria-label` matches for "reject" and "decline".
- Second pass: text match on `button`, `[role="button"]` and `a` elements. Text must be 1 to 40 characters and match one of `TEXT_PATTERNS` (reject all, decline all, only necessary, reject non-essential).
- `isVisible()` requires a connected element at least 2x2 px, not `visibility: hidden`, not `display: none`, and not `pointer-events: none`.

## Limits

Closed shadow roots and cross-origin iframes are not searched. See the README.
