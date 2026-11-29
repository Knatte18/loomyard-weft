---
round: 1
focus:
  - "internal/planglyph/typesload.go and gateslot.Pool.Acquire: does the deadline end every blocking step of the acquire, and what is left behind (queue entry, lock file, wait record, late-granted lease) when it expires?"
  - "Bounded slot wait across every NewSlottedIndex caller (plan gates, webster, weaver): how do the scan fallback's findings differ from the typed load's, and what does each gate then do with them? Check against the amended entry and the repository's specs and docs that describe the fallback."
  - "Root cause and the entry's 'find which check scales badly under load': does the code bear out the slot wait as the cause, or can another step on the validate-plan path (quarry passes, git subprocesses, run-record or file locks, seam-test and doc.go walks) still run unbounded or scale with load?"
  - "Stage reporting coverage: on each validate-plan flag path (--part, --rework, --require-approved, --overlay) and each lock or subprocess wait, is the stage printed the one then running, or can an earlier stage name stay current while later work runs?"
  - "internal/loomcli/validateprogress.go: check the start/report/name/end ordering (timer against report, duplicate or missing lines, writes while holding mu to a blocked stderr, reuse of one reporter) and whether other wireLightweight verbs are affected."
  - "internal/loomcli/wiring.go testing.Testing() switch and the reporter's tests: does it follow the repository's rules for test seams, is the production wiring covered at all, and which added behaviors (repeat interval, bound's production value, scan-fallback stage) have no coverage?"
  - "internal/planglyph/index.go NewSlottedIndex: with a nil pool it no longer returns NewIndex; is behavior equivalent for every caller, and do the exported doc comments and package docs still match?"
  - "_lym/landing/summary.md: check its claims against the diff (cause, which stages are named, which callers share the bound, test claims) and whether the Door and Blast radius lines cover what the diff can break."
---

Seeded from the board entry, the change description, the commit messages and the range diff.
The answer key is a decision record alone, so the entry under `## Goal` is the measuring stick.
