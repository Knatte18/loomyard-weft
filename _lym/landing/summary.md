# Size rewrite blocks from measured context, and start leads safely

`lym rewrite divide` sized every block at 1.25 context tokens per byte,
and the coordinator of a rewrite had to compare the measured peaks with the target and set `--rate` by hand.
The rate now comes from the blocks already checked in the same worktree.

- `lym rewrite check` stores the peak context of a block that passes, with its round, model, effort and file bytes,
  in `.lym/rewrite/measurements.json`.
  Checking the block again replaces its measurement.
- `lym rewrite divide` takes its rate from the measurements of the same round, model and effort.
  The rate is the peak less `StartTokens`, per byte of the block's files.
  Without a usable measurement it is `DefaultRate`.
  The output holds the rate as `rate` and its origin as `rate_from`.
- `--rate` stays as an override only; its default is now 0, which takes the measured rate.

The coordinator's text, `rewrite-coordinator-spec`, changes with it:

- The step on setting `--rate` is gone, and a pilot takes at least one block near the full context target.
- The number of leads that run at once is agreed with the operator, 6 by default.
- A round starts with one lead on one area; the others start once that area's blocks pass their checks.
- A lead checks that its skills are loaded before it starts a worker.
  When one is missing it starts none, names it in its report and ends,
  since `lym shuttle run` skips a skill that fails to load with a logged warning alone.

The text has the coordinator run its leads in the background, which each engine's `edit-directive` forbade.
The directive now makes one exception: a command the agent's instructions tell it to run in the background,
started through the shell tool and never with `&`, `nohup` or `setsid`.

## Design decisions

- With several measured blocks the highest rate counts, so that a block like any measured one stays within its target.
  One unusually costly block therefore makes the later blocks smaller; `--rate` overrides it.
- A block whose peak is at most twice `StartTokens` does not count, since at least half of its peak is the start cost.
- Only a block that passes its check is measured.
  A worker that crashed, skipped files or ran on another model has a peak that says nothing about the block's cost.
- A measurement is keyed by the time its plan was made as well as the block's name,
  since the pilot's plan and the whole round's both hold a `short-001`.
- A plan now records each block's bytes.
  A block of a plan written before this change has none, so its measurement never sets a rate.
- The exception in the edit directive applies to every role, not the coordinator alone,
  because the shed driver's instructions also have it run its loop as a background job.

`TestMeasuredRateIsTheHighestOfTheBlocksThatCount` in the new `internal/rewriteengine/rate_test.go` is the one new test function.
No test of the package covered how blocks are sized.
The existing flow test in `internal/rewritecli` now also divides a round again after a check, at the measured rate and with `--rate`.

## Check by hand

- That a coordinator starts its leads in the background and learns when each ends.
  No live session has run the new text, on Claude or on Codex.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
