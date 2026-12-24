---
round: 1
ledger:
  - key: push-after-closed-heredoc-passes-guard
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: shuttle-run-allows-push-for-any-caller
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cleanup-kept-reason-names-refused-push
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lym-pushes-your-commits-claim-too-broad
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the diff makes the asked change (both edit directives drop the push permission, a `push` guard row refuses the command on both engines, the orch keeps its push), with no BLOCKING finding.

Open:
- The push row misses a `git push` on a line after a closed heredoc.
- `lym shuttle run` exempts every caller from the push row, a run's own agent included; the exemption should depend on who calls.
- The driver guide sends the driver to a cleanup report whose kept reason names a `git push` delete its guard refuses.
- The refusal and edit directives say lym pushes every commit, which does not hold for a commit on the prime's code branch.
