---
type: Reference
description: How YT Playlist Decay reads playlist rows, scores them and shows the ranking.
tags: [architecture, userscript, youtube]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

One file: `yt-playlist-decay.user.js` (version 1.0.2). It `@require`s yt-core-lib 1.4.0 and uses the `Ytk` API.

## Startup

- Exits if `Ytk` is missing, if feature `decay` is off, or if the page is not a playlist surface.
- A playlist surface is `/playlist`, any URL with `list=`, or a page with `ytd-playlist-panel-renderer`.
- Registers one menu entry `Settings…` and one toolbar button `Decay`.

## Flow of `decay()`

1. `readRows()` finds the row root (`ytd-playlist-video-list-renderer` on `/playlist`, else the panel) and reads each row with `Ytk.readRowNode`.
2. `scoreRows()` computes `10 + 45*depth + 30*length + 15*size`, minus 40 if watched, clamped 0-100.
   - depth = `index / (rows - 1)`.
   - length = `min(1.5, seconds / longSeconds)`, or 0.15 if no duration.
   - size = `min(1, rows / 200)`.
   - `longSeconds` = `max(300, decayLongMinutes * 60)`.
3. Rows at or above `decayMinScore` are sorted by score, then index, and cut to `decayMaxRows` (max 300).
4. `Ytk.panel` shows counts, total watch time, notes and the ranked rows. Colour: 70+ red, 55+ orange, else green.

## Settings

`decayMinScore` (40), `decayMaxRows` (80), `decayLongMinutes` (60). Stored in the core `settings` blob.

`durationOf()` exists in the file but is not called; rows use `Ytk.readRowNode` instead. [VERIFIED by reading the code]
