---
dispositions:
  - id: F15
    disposition: fixed
---

# Fixer report — code review, round 2

## Changes

- **F15** (commit `ae732320b`): `seedHaltedRun` in `internal/viewcli/hubs_test.go` sets the beam autonomy level with `configengine.Set` on the default layer, with the value `beamsetting.AutonomyHalts`, in place of `hubforge.SeedBoltConfig` and its literal text.
  - The facts the finding left unverified: the level is read from the Bolt checkout's file with no commit, since `TestListHubs` passes at tier1 without one, so no commit was added.
  - Red-checked: `TestListHubs` at tier1, with `readHalt`'s level replaced by `dobbyengine.AutonomyOff`, ran and failed at `internal/viewcli/hubs_test.go:134`, showing `inbox 0` where `inbox 1` is wanted.
    The break is restored.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
