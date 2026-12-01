---
round: 1
ledger:
  - key: loomcli-serial-tests-without-parallel-or-state-comment
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: parallel-test-count-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two keys.

`loomcli-serial-tests-without-parallel-or-state-comment` (F1):
tier0 tests in `internal/loomcli` that touch no process state lack `t.Parallel`,
serial tests lack a comment naming the state they touch,
and the change description's "What stays serial" names only some of the serial classes.
Relabelled from LOW/scope because the finding cites a violation of `PATTERN-test-speed`.

`parallel-test-count-overstated` (F2):
the count of newly parallel tmux-tier tests is one too high in commit `547298fb5`'s message;
the review points the fix at the change description's "What changes" bullet.
