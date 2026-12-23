# Size lym rewrite blocks from the context earlier workers used

`lym rewrite divide` now takes its rate, the context tokens a worker spends per byte of its files,
from what earlier workers used, so nobody has to work out `--rate` by hand.
The rewrite coordinator spec also changes how leads are started, so that the coordinator can start them
without breaking the shell rule of its own prompt.

## Measured rate

- `lym rewrite check` stores the peak context of a block that passes, in the worktree's `.lym/rewrite/measurements.json`.
  Checking the same block again replaces its measurement.
  A block whose peak reads zero stores nothing.
- A failing block is not measured: a worker that ran on another model, say, tells nothing about the cost.
  A repaired block is measured when it is checked again.
- `divide` takes the highest rate among the measured blocks of the same round, model and effort,
  so that a block does not pass its target.
  The rate is the peak less `StartTokens`, per byte of the block's files.
  A block whose peak is at most twice `StartTokens` does not count, and with none that counts, `DefaultRate` applies.
- `divide` prints `rate` and `rate_from`.
- `--rate` stays as an override.
  It now defaults to 0, which takes the measured rate, and a value that is not finite is refused.
- One unusually costly block keeps later blocks small for as long as the worktree's measurements last;
  `--rate` overrides it.
- A block of a plan now records `bytes`, the size of its files.
  A plan written before this change lacks it, so its blocks never set the rate.

## Leads

- The edit directive of both engines still forbids background processes,
  with one exception: a command the agent's instructions tell it to run in the background,
  started through the shell tool and never with `&`, `nohup` or `setsid`.
- The shed driver prompt no longer offers `wait <pid>`, which needs a launch with `&`.
- The coordinator agrees with the operator how many leads run at once, 6 by default.
- A round starts with one lead on one area, and the others start once every block of that area passes.
- A lead that is missing a skill starts no worker and reports it,
  since `lym shuttle run` skips a skill that fails to load with only a logged warning.
- A round's pilot takes at least one block near the full context target,
  and every pilot block is checked before the next `divide`, which replaces the plan `check` reads.

## Check by hand

- Only a passing block's peak is stored (`check` in `internal/rewritecli/cli.go`).
  A block that fails for a reason that leaves its peak valid, such as a changed line of code, loses that measurement,
  and one that passed earlier and fails later keeps its earlier one.
- Starting a lead in the background on the Codex engine, and Codex reporting a background job's exit
  to the shed driver, rest on the prompt text alone; try both in a Codex session.

## Merge danger

**Door:** two-way
**Blast radius:** agents
