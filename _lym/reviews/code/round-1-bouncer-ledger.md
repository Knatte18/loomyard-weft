---
round: 1
ledger:
  - key: mid-run-detach-unreported
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: owned-elsewhere-detached-fails-catchup
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: detach-read-scans-dirty-paths
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened every key.

- `mid-run-detach-unreported` (F1, relabelled from `decision` to `design`):
  the pass's scoped catch-up in `internal/battencli/catchup.go#catchUpRun` succeeds on a detached run and drops the report's detached list, so no notice follows.
  The review leaves the fix open between documenting the limit and handing the detach to the dobby.
- `owned-elsewhere-detached-fails-catchup` (F2): in `internal/dobbyengine/catchup.go#CatchUp` the owned-elsewhere case precedes the detached one,
  so the hand-over's pair push fails on the detached HEAD.
- `detach-read-scans-dirty-paths` (F3): `internal/battencli/catchup.go#readRunForCatchUp` runs a full status read whose dirty paths it discards,
  and a failure of that read fails the whole catch-up.
