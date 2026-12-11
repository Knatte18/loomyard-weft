---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause saying a watcher that finds another one running reads no worktree list is false: on a hub with a recorded shortname, orchAgentName (internal/orchcli/watch.go:277) calls beamSlug, and so PrimeName, before watcher.Run. The clause is left out; the rest of the proposal is applied."
---

## Changes

- F2: in `_lym/landing/summary.md`, the `internal/orchcli/watch.go` bullet now says that `relaunchAfterExit` takes the beam slug as a parameter, so the tier-0 harness can drive the relaunch,
  and that the watch command reads the slug when it relaunches an exited orch.
  `lym loom validate-description` was run after the edit.

No code or test changed, so there is no commit, gate run or red-check.

The comment at `internal/orchcli/watch.go:310` makes the same claim as the dropped clause.
No finding names it, so it is unchanged.

## Self-check

No fork returned a finding (fix-code-correctness, fix-code-consistency, fix-proposal).
The consistency and proposal forks noted the `watch.go:310` comment above as outside the change set.

## Disputed

## Deferred

## Rulings
