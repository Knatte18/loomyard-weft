# Each gate chooses where it runs: auto, local or farm

Until now a gate tier run went to the farm whenever `gate.farm.enabled` was set and a farm was connected,
and `farmchoice.go` waited on whichever machine was expected to finish first.
Nothing let an operator or a caller choose the machine:
running one side of a farm comparison on this machine alone meant stopping the farm server by hand.

## What changes

- **`beam.gate_host`**, a new per-task beam setting taking `auto`, `local` or `farm`.
  It is read like the other per-task settings, through `dobbyengine.LookupGateHost` over the chain `hubgeom.TaskSettingChain` builds:
  the task's worktree files and board entry, then its project, up to the prime.
  With no place setting it, the template's `auto` applies.
  A board entry's `run_settings` and a plain project's take it.
  A value outside the three is refused naming the key, the values and the way forward.
- **`lym gate test --host auto|local|farm`** replaces the setting for one call.
  The detached runner's call key carries the flag, so a call with `--host` never joins a run without it.
  A value outside the three is refused before any tier runs.
- **What each value does**, read only while the farm is on (`gate.farm.enabled` and `gate.farm.listen` set):
  - `auto` is the existing choice: wait on the machine expected to finish the run first.
  - `local` never routes a tier to the farm and never starts the farm listener.
  - `farm` pins the wait to the farm through a new `gateslot.Placement.Pinned`.
    `gateslot.ChooseMachine` still computes both finishes, so the lease request carries the expected farm run time,
    but a pinned run does not move off the farm for a faster local finish.
    When the farm stops being a candidate, because it is down or no farm is connected, the run waits on this machine.
    So a gate never waits on an absent farm.

## Design decisions

- The setting lives in `beam.yaml` as `beam.gate_host`, not in `gate.yaml`.
  The per-task lookup reads only beam keys, and the requirement is inheritance task → project → prime like `beam.pull_request` and a task's account.
  No per-gate key was added.
- A tier that cannot go to a farm stays local under `farm` too: a non-`go-json` tier, a shared build, a memory cap, an `-overlay` flag, a temp checkout or `--copies`.
  `farm` narrows the choice among the machines that can take the run; it does not lift those bounds.
- A farm lost less than `farmlisten.RedialGrace` ago is still waited for under `farm`, exactly as under `auto`.
  That wait is bounded, and a farm still absent after it sends the run to this machine.
- A setting that does not read, such as an unreadable board or a refused value, does not fail the call.
  It prints its cause and the way forward on stderr, and the call places its tiers as `auto` does.
  Gates run from many places, and a broken setting should not stop them all.
- The board files' per-beam setting columns do not show `beam.gate_host`; they show only the settings that existed before.

## Tests

- `TestChooseMachine` gains two rows: a run pinned to the farm stays there though this machine finishes first,
  and a run pinned to the farm waits locally when no farm is a candidate.
- `TestFarmRoute` gains rows for a call whose host is `local` (stays local) and `farm` (goes).
- `TestLoadConfig` gains a row loading `gate_host: farm` from a local layer, and one refusing an unknown value with the key, the values and the way forward.

## Docs

`internal/gatecli/doc.go`, `internal/dobbyengine/doc.go`, the `beamsetting` package doc, the `lym gate test` help, the `lym board upsert` help
and `pattern/PATTERN-config-layers.md`'s list of per-task beam settings name the new setting.

## Merge danger

**Door:** one-way
**Blast radius:** gate

A board entry's `run_settings` or a worktree's `beam.yaml` that sets `beam.gate_host` is refused by a binary that predates this change.
Once a value is set, reverting the landing commit leaves that value where the reverted binary refuses it until someone removes it.
A mistake in the routing itself sends tier runs to the wrong machine, or keeps them off the farm, without failing them.
