# AGENTS.md — yt-playlist-decay-userscript

Read the collection [`AGENTS.md`](../AGENTS.md) and [`PLAN.md`](../PLAN.md) first. Documentation
lives once in the umbrella repo at `c:\ws\docs\okf\` — do not copy it here.

## Rules for this script

1. Requires `yt-core-lib`. Never copy storage, InnerTube or UI code here.
2. **EXACTLY ONE context-menu entry**: `Settings…` calling `Ytk.openSettings({...})`.
3. The action button comes from `Ytk.mountToolbar`. Never draw a bar or a floating widget.
4. No `innerHTML` — YouTube enforces Trusted Types and the throw is silent inside handlers.
5. **Strictly read-only.** No `Ytk.addVideos`, `Ytk.removeVideos`, no InnerTube writes, no AI call.
   Ranking is advice, never action.
6. Gate on `Ytk.featureOn('decay', true)` and return early when off, then guard on the page.
7. Keep the score **transparent and documented** (header comment + README table). If a term is added,
   document it in both places, and keep the result clamped to 0–100.
8. Do not store anything. The three knobs are read from the shared `ytk.settings`; storage of
   feature state belongs to the settings script and the core.

## Verified DOM facts

- Rows: `yt-lockup-view-model` (current), `ytd-playlist-video-renderer`, and the sidebar
  `ytd-playlist-panel-video-renderer`.
- Lockup id = `node.contentId`; title = `node.metadata.lockupMetadataViewModel.title.content`.
- Duration exists only as a string (`/^\d{1,2}:\d{2}(?::\d{2})?$/`) found by a deep walk of
  `content` / `text` keys.
- "Already watched" is `yt-thumbnail-overlay-progress-bar-view-model` or
  `ytd-thumbnail-overlay-resume-playback-renderer` inside the row. It means *watched or started* —
  YouTube does not distinguish, which is why the penalty is configurable.

## Known limitation

`total` (playlist size) is the number of **rendered** rows, not the playlist's real length: YouTube
only renders what you scroll past. A 900-video playlist scored from 60 rendered rows looks smaller
than it is. Deep scanning the playlist through InnerTube would fix it; it was deliberately not added
so this script stays network-free.

## Not verified live

The scoring weights come from the old toolkit and were never validated against a real "I actually
deleted this" dataset. They are a heuristic; treat a score of 60 as a suggestion, not a verdict.

## Shared toolbar caveat (core 1.2.0)

Each userscript runs in its own sandbox, so the core's `toolbarEl` module state is **per script**.
With several collection scripts installed, core 1.2.0 therefore draws one `.ytk2-bar` per script, all
at `left:16px;bottom:16px` — they overlap and only the top one is clickable. Core **1.3.0** fixes it
by reusing the bar already in the DOM (`toolbarEl = document.querySelector('.ytk2-bar')`).

This repo pins the versioned `yt-core-lib-1.2.0.js` URL on purpose (immutable require, no surprise
core changes). When the collection moves to 1.3.0 on `main`, bump the `@require` here in the same
commit as the rest — do not point at the unversioned `yt-core-lib.js`.
