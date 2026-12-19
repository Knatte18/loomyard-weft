---
round: 1
focus:
  - "Scope against the decision record's Goal: the diff touches only internal/gitrepo. For each of the five numbered scope items (heap profile per long-lived process kind, fix at each cause, stop processes that only wait for another, bound runtime headroom, before/after anonymous memory), settle whether the diff or a recorded departure accounts for it, including the three `loom step` processes per run, `loom drive`, `loom checklist`, `creel hook-wait` and the `gate` processes."
  - "Change description and measurements: settle whether the record's required before/after anonymous memory figures, per process kind and per run, are stated anywhere, and whether the figures quoted in the commit message and the `objectCacheSize` comment were measured on the path the change alters."
  - "Root cause: settle whether go-git's object cache accounts for the memory of the process kinds the record names, or only some of them, and whether the `Root-Cause` trailer and the comments claim more than that."
  - "Idle release in internal/gitrepo/gogit.go: check what else stays live in a waiting process (pack indexes, other go-git caches or buffers, objects still referenced by callers), how `releaseIdle` and the timer behave with several stores, a long read or a short poll interval shorter than `objectCacheIdle`, and the cost of `debug.FreeOSMemory` and the smaller 16 MiB bound on read-heavy verbs."
  - "The new assertion block in internal/gitrepo/gogit_test.go: settle whether it fails without the drop, whether a timer and process-shared store are safe inside and after the `synctest` bubble alongside parallel tests, and whether it follows the repository's test rules and the function's step comment."
---

The diff is two commits in `internal/gitrepo`, while the record's Goal reaches across every long-lived lym process kind.
The record's Decisions and Scope sections are empty, so the Goal block is the answer key.
The repository has no plan for this run.
