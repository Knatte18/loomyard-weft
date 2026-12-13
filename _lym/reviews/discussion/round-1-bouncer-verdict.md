---
verdict: CONTINUE
rationale: "Round 1 carries 12 gating design findings: F1-F5 are BLOCKING and F6-F12 are MEDIUM. F13-F16 (design, LOW) and F17 (consistency, LOW) do not gate. No finding was relabelled."
---

This is the first round, so there is no prior ledger and no key recurs.

The gating findings:

- **BLOCKING:** tented merge tasks have no way to merge (F1).
  `lym webster reset` writes the code store from inside a tent (F2).
  A commit hook that runs `git add` is refused (F3).
  Host staging can enter a nested repository (F4).
  A symlinked stage directory writes another worktree's index (F5).
- **MEDIUM:** `commit -a` (F6), commit message hooks (F7), the floor moving before the ref swap (F8), the resolver's shim rule (F9), symlink swaps under host operations (F10), the latency measurement (F11) and two unresearched facts (F12).

F8 cites the declared text of `PATTERN-tent-git-writes`.
It gates as a MEDIUM `design` finding, keeps the reviewer's severity and is not downgraded.

The review carries no `## Focus departures` section, so there is nothing to ratify or reject.
No finding is of class `decision`.
F11's fix names a parent decision only as its fallback, and the writer can choose a case the run is able to measure.
