---
type: Reference
description: Design decisions behind YT Playlist Decay, taken from AGENTS.md and the code.
tags: [decisions]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- **Read-only.** The script never adds, removes or reorders rows. Actions belong in another repo.
- **One menu entry and the shared toolbar.** Only `Settings…` and the `Decay` toolbar button.
- **No `innerHTML`.** The panel uses `Ytk.kv`, `Ytk.note` and `Ytk.h`.
- **Depth uses rendered order.** A partly scrolled playlist still gives a ranking over fewer rows.
- **Unknown duration gets 0.15 of the length weight.** The panel warns the ranking is conservative.
- **`num()` avoids `||`.** A stored `0` must stay `0`. Keys are read from `raw()` because `Ytk.settings()` only returns core defaults.
- **`onSave` merges settings back.** Core rebuilds settings from its own defaults on save and would drop the `decay*` keys.
- **`GM_xmlhttpRequest` and `@connect *` stay.** The shared settings popup has an AI section that needs them.
- **Every weight is visible.** The panel and README state the weights. An unexplained ranking is a bug.
