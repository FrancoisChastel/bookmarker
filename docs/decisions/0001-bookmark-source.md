# 0001 — Bookmark Source

**Status**: Accepted
**Date**: 2026-05-27

## Context

The pipeline needs a way to read tweets the user has bookmarked on X/Twitter. The source choice is foundational: it shapes auth, incrementality, cost, and how fragile the system will be to X-side changes.

X's API pricing changed materially in 2023, which reshapes the calculus — the "obviously correct" option (official API) is now economically unattractive for personal use.

## Options Considered

### 1. Official X API v2 — `GET /users/:id/bookmarks`

**Pros**
- Structured JSON: `conversation_id`, `referenced_tweets`, `entities` give clean thread reconstruction.
- Incremental via pagination tokens — no re-processing past bookmarks.
- ToS-clean; survives UI redesigns.

**Cons**
- **Pricing.** Free tier does not include bookmark reads. Basic tier ≈ $200/month for 10k reads with severe per-endpoint rate limits (≈10 req / 15 min on bookmarks). Pro tier ≈ $5,000/month.
- OAuth 2.0 PKCE flow with `bookmark.read` scope — non-trivial setup (app registration, callback URL, token storage, refresh logic).
- Even paid tiers throttle the bookmarks endpoint specifically.

**Verdict**: Best engineering, worst economics for personal use.

### 2. Browser extension / userscript (DOM scraping)

**Pros**
- Zero cost.
- Uses the existing logged-in browser session — no OAuth dance.
- Full visual fidelity: media, quotes, full thread context.
- Can be incremental (track last-seen bookmark ID locally).

**Cons**
- Fragile: X ships UI changes regularly; selectors break without warning.
- ToS grey area (personal use on own data is defensible but legally untested).
- Requires the browser to be open, or a scheduled headless run inside it.
- Thread reconstruction is harder — you scrape rendered DOM, not a clean conversation graph.

**Verdict**: Cheap and powerful, but carries a maintenance tax.

### 3. Manual X data export (ZIP from settings)

**Pros**
- Zero auth, zero code to fetch.
- Official Twitter-provided — no ToS risk.
- Complete archive of every bookmark ever made.

**Cons**
- **Not incremental** — each refresh means requesting a fresh archive (~24h wait) and re-diffing.
- `bookmarks.js` is JS-wrapped JSON (`window.YTD.bookmark.part0 = [...]`) — minor parsing.
- Contains only **tweet IDs + URLs + bookmark timestamps**, NOT tweet content — hydration is still required.

**Verdict**: Excellent backfill source; weak as the recurring pipeline.

### 4. Hybrid — lightweight capture + oEmbed hydration

A focused extension/userscript captures only bookmark URLs (much less fragile than scraping full tweet bodies); a CLI hydrates content via the public oEmbed endpoint (`publish.twitter.com/oembed`).

**Pros**
- Small, focused extension surface.
- oEmbed requires no auth and works for any public tweet by URL.
- Heavy lifting lives in a testable CLI.

**Cons**
- oEmbed returns rendered HTML, not structured fields — HTML parsing required to recover author/date/text.
- Threads need N oEmbed requests for an N-tweet thread; oEmbed has undocumented but real rate limits.
- Fails for deleted, protected, or age-gated tweets.
- Still inherits some extension fragility.

**Verdict**: Pragmatic middle ground when option 1's price is a no-go.

### Also considered, rejected for now

- **Nitter mirrors** — most public instances were killed after API lockdown; remaining ones unreliable.
- **Playwright with session cookies** — same ToS grey area as option 2, brittle in the same ways, more moving parts.
- **RSS-Bridge / third-party adapters** — exist, require session cookie injection, break frequently.

## Decision

**Phase 1 (now): Option 3 — manual X data export.**

Rationale:
- Fastest path to a working end-to-end pipeline; no auth, no rate limits, no scraping fragility.
- The hard problems (thread reconstruction, classification, knowledge extraction, Obsidian writes) can be designed and validated against real data immediately.
- Re-running the pipeline is cheap because state is keyed by tweet ID — re-importing the same archive produces a no-op.

**Phase 2 (later): Option 4 — hybrid extension + oEmbed.**

Adds incrementality once the core pipeline is stable. The extension only needs to do one job (emit bookmark URLs to a watch file/queue), keeping its surface minimal.

**Phase 3 (only if justified): Option 1 — official API.**

Reserved for a future where X API pricing changes or the tool is shared widely enough to warrant per-user OAuth.

## Implications

- The data layer must treat **bookmark ID** as the idempotency key. Re-importing the same archive must not duplicate notes.
- The export gives us tweet IDs and bookmark timestamps but **not tweet content** — a hydration step is required even in Phase 1. Initial hydration options:
  - oEmbed for one-shot text extraction (simpler).
  - Or: skip hydration in Phase 1 and require the user to paste/save raw tweet text alongside the export for high-value tweets only.
  - To be decided in a follow-up doc.
- Thread reconstruction in Phase 1 relies on whatever signal the export provides (likely just the bookmarked tweet ID); full thread context may need oEmbed or a downstream pass.
- State storage (SQLite) tracks: bookmark ID → processed status, last hydration attempt, target note path.

## Open Questions

- Does the export include enough metadata to detect thread membership, or do we always need to hydrate?
- For Phase 1, do we hydrate via oEmbed at import time, or do we save shells and hydrate on-demand?
