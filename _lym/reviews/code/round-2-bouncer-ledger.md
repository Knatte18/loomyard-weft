---
round: 2
ledger:
  - key: testmain-prefix-missing-space-gateslot-mismatch
    rounds: [1]
    status: resolved
  - key: unrequested-step-loop-signal-wait
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: shuttleengines-still-imports-tmuxkit
    rounds: [1]
    status: resolved
  - key: leaf-packages-doc-stale-lymtemp-fswatch
    rounds: [1]
    status: resolved
  - key: merge-danger-door-understated
    rounds: [1]
    status: resolved
---
Round 1 raised five findings, one of them gating: the testmain prefix that no longer matched gateslot's match.
Round 2 reports that one and three others resolved: the shuttleengines import of tmuxkit, the stale leaf-packages pattern file and the merge-danger lines.

One key stays open, the step loop's signal-delivery wait.
In round 1 it was a decision on an unrequested change.
The parent then ruled that the code stays, provided the change description names the wait and why the branch needs it.
In round 2 the only remaining gap is that missing bullet in `_lym/landing/summary.md`, so the class is now `consistency` and the fix is a local text addition.
The reason to state in the bullet is not yet established.
