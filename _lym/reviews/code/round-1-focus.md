---
round: 1
focus:
  - "internal/orchengine/watcher_compact.go, new interrupted-compact exit: does a turn end read after the typed /compact with no compaction boundary reliably mean an interrupt, and can it misfire on a slow but healthy compact or on a turn end that predates the typed command?"
  - "internal/orchengine/watcher_compact.go and state.go: on both aborts (interrupt and handoff timeout), are the phase, the aborted mark and last_abort_reason set, the automatic triggers held for the soft idle, and the session marked at rest, with no state left that keeps the cycle stuck or double-starts one?"
  - "internal/orchengine/watcher.go tickIdle: does a pending request now start ahead of a held hard cap, and does that change leave every other held-trigger and turn-end path as before the diff?"
  - "internal/orchengine/watcher_compact_test.go: does the test show that an interrupted compact followed by a clear request ends in a clear, as the board entry asks, and does it also cover the handoff-timeout case the entry names?"
  - "The move of the compacting phase into watcher_compact.go: is it a pure move apart from the intended change, with doc.go and the filelength_test.go limit kept consistent?"
---

Seeded from the board entry's Idea and the single commit's Root-Cause trailer.
