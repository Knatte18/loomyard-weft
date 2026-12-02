---
round: 2
focus:
  - "internal/kwinplace/planner.go `firstHubHome` and `StandInAnchor`: settle whether the first hub home is taken only from places entries whose window is open on that home desktop, whose worktree is not the prime, and whose placement mode is `next`, so that no entry the `next` mode never counted to (the prime's, a `same`-placed one, one whose window has closed) supplies the desktop `Plan` treats as already counted."
  - "internal/kwinplace/flow.go `placeLocked` and the plan log line: settle whether a window that has a home logs an anchor that did not decide its placement."
---

Round 1 left a gating finding on the first-home rule and a NIT on the plan log.
