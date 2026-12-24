---
round: 1
ledger:
    - key: drain-takes-new-sent-runs
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: failed-release-record-outlives-serving-farm
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: down-reason-points-to-list-without-cause
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: sole-parsers-names-deleted-lacking-notice
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farmcore-still-described-as-deciding-server-starts
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, first round, five findings, all open.

- The restart of a peer service as another build holds this machine's farm server but not the runs its own hubs send (`lymnet/peerservice/drain.go`, `waitOutSentRuns`). The fix adds a hold on the hub's farm listener, a new contract.
- A put-in release recorded as failed after the two-minute bound stays recorded while its server serves (`lymnet/farmserve/serverkeeper.go`).
- `DownReason` in `lymnet/farmlisten/state.go` sends the operator to `lym peer list` for causes it does not list.
- `pattern/PATTERN-sole-parsers.md` still names two deleted functions.
- `pattern/PATTERN-leaf-packages.md` and `docs/overview.md` still give `farmcore` the farm server's starts.
