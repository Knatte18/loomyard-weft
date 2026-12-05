# Preflight refuses a hub with gate tiers but no tier0

A hub whose `gate.yaml` declares `gate.tiers` entries but no `tier0` refuses every `lym gate test` call,
because `tier0` is the tier a call without `--tier`, `--upto` or `--gate` runs.
A run on such a hub started, spent tokens on its agent rows, and left each agent unable to run a test.
Agents then fell back to `go vet` alone, so changes landed with their tests compiled but never run.

Closes #395
Closes #398

## What changes

- The Preflight row of every loom recipe gets a gate config check, `preflightshed.Checks.Gate`, wired from `Env.PreflightGate`.
  It loads the hub's `gate.yaml` at each call and refuses a hub that declares tiers but no `tier0`.
  The run stops as stuck with the reason `gate config check failed: …`, before any agent row runs.
  It runs after the drift check and before the hardener check.
- `gateslot.Config.RequireTier0` is the new refusal.
  It names the `lym config gate --set 'tiers.tier0={command: ..., all_targets: ..., timeout_min: ..., counter: ...}'` command,
  built by `gateslot.Tier0SetCommand`.
  `Config.Gate` now delegates its `tier0` refusal to it, so the preflight and a gate key's lookup share one text.
- The `lym gate test` refusal for a hub with no `tier0` names `gate.tiers.tier0` and the same set command.
  It tells a session that is not the prime to report `status: FAILED` naming `gate.tiers.tier0` to its parent and to run no test any other way.
  This replaces the generic `lym config gate` refusal plus role clause for this case.
  `internal/gatecli/doc.go` describes the exception.

## Design decisions

- A hub that declares no tier at all still starts runs.
  `gateslot`'s fresh-hub rule stays: such a hub has no tests yet and runs its gates with lints alone.
  Refusing it would undo that documented rule and change many fixtures.
  Its agents meet the reworded `lym gate test` refusal instead, which now gives them a way forward.
- The preflight passes an absent `gate.yaml`, since every gate call refuses that with its own way forward.
  Any other load failure is returned, because every gate call of the run would meet it too.
- `preflightGate` reads the config dirs at each call rather than capturing them at wiring time.
  The drift check's wiring in `internal/loomcli/wiring.go` was changed the same way.

## To check by hand

- Run a loom recipe on a hub whose `gate.yaml` declares only `tier1`.
  Preflight should stop the run with the gate reason and the set command.
  The tests cover the check and its wiring, not a whole run.
- The `lym gate test` refusal text lives in `noTier0Refusal` in `internal/gatecli/tiers.go`.
  It is a long single line; confirm it reads well on a terminal.

## Merge danger

**Door:** two-way
**Blast radius:** gate
