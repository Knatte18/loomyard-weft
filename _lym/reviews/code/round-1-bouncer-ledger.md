---
round: 1
ledger:
  - key: runmaywrite-creel-inbox-in-hub-container
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: judge-passthrough-covers-zero-hub-target
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: keeper-hub-held-refusal-omits-own-path
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: blast-radius-understates-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found that the diff does what the goal asks, with four defects left.

- `runmaywrite-creel-inbox-in-hub-container` (gating): the `RunMayWrite` refusal in `internal/sandboxhub/sandboxhub.go` tells the operator to run `lym creel inbox` in the hub container, which is no git worktree.
- `judge-passthrough-covers-zero-hub-target`: `Judge` passes through every `hubregistry.ErrUnresolved`, so a target shortname no hub records loses the judge's own way forward.
- `keeper-hub-held-refusal-omits-own-path`: the Slack keeper's hub-held refusal names only the other hub's path.
- `blast-radius-understates-diff`: the change description's blast radius names only `hubregistry`.
