---
round: 2
ledger:
  - key: mid-run-detach-unreported
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: owned-elsewhere-detached-fails-catchup
    rounds: [1]
    status: resolved
  - key: detach-read-scans-dirty-paths
    rounds: [1]
    status: resolved
---

Round 1 opened every key.
Round 2 raised no new key.

- `mid-run-detach-unreported` (F1 in both rounds): the pass's scoped catch-up in
  `internal/battencli/catchup.go#catchUpRun` succeeds on a detached run and drops the report's detached list,
  so no notice follows.
  The parent ruled it in scope.
  Round 2's fix asks the pass to post one notice to the run's parent, guarded by a per-detach marker,
  without refusing the pass.
- `owned-elsewhere-detached-fails-catchup`: resolved in round 2.
  `CatchUp` lists such a run as detached only and calls no hand-over.
- `detach-read-scans-dirty-paths`: resolved in round 2.
  The detach read goes through `fabricengine.ReadHeadDetached` and runs no status.

The round 2 review also records, outside its findings, that `_lym/landing/summary.md` lags the code
and that its blast radius may name too little.
