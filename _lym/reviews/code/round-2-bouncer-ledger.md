---
round: 2
ledger:
  - key: goal-waiting-process-fixes-unbuilt
    rounds: [1, 2]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: goal-profiles-and-before-after-figures-missing
    rounds: [1, 2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: objectcachesize-comment-figure-and-inferred-cause
    rounds: [1]
    status: resolved
  - key: ref-only-reads-restart-idle-wait
    rounds: [1]
    status: resolved
  - key: idle-release-right-after-read
    rounds: [1]
    status: resolved
---

Round 1 opened five keys: two BLOCKING gaps against the decision record's Goal and three local ones in `internal/gitrepo/gogit.go` and the change description.

Round 2 reports the three local ones resolved:
the cache-size comment no longer quotes the incident figure, ref-only reads no longer restart the idle wait, and a release no longer fires right after a read.

The two Goal gaps stay open.
`goal-waiting-process-fixes-unbuilt` is narrower than in round 1: the lower collector growth target for waiting commands now delivers Goal point 3, but Goal point 2 (folding waiting processes, loading less per verb) is unbuilt.
`goal-profiles-and-before-after-figures-missing` is unchanged: no heap profiles, incomplete before figures from a binary of no named commit, no after figures, no per-run total, and a stated target weaker than the Goal's.
Both need the parent: further work, or a ruling.
