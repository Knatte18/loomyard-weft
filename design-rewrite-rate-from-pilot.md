# Size the blocks of lym rewrite from the context earlier workers used

`rewrite-rate-from-pilot` · Task · enhancement, cli · running · Code-Burler-Review

## Goal

`lym rewrite divide` sizes its blocks from what earlier workers used, so nobody works out `--rate` by hand.

## What was seen

`DefaultRate` in `internal/rewriteengine/divide.go` is 1.25 context tokens per byte, the same for every round and model.
`lym rewrite check` measures each worker's peak context, but only prints it.
The coordinator spec has the coordinator compare the peaks with the target and set `--rate` itself.

## The change

- `check` stores the measured peak of a finished block with the block's round, model with effort, and file bytes.
  A block with no transcript, whose peak reads zero, stores nothing, and checking a block again replaces its measurement.
- `divide` takes its rate from the stored measurements of the same round and model with effort.
  The rate is the peak less `StartTokens`, per byte of the block's files.
  With several blocks measured, lean to the high side, so that a block does not pass its target.
- A block too small to say much about the cost per byte, since most of its peak is the start cost, does not set the rate.
- With no usable measurement, `divide` uses `DefaultRate`.
- `divide` prints the rate it used and where it came from.
- Judge whether `--rate` still earns its place; keep it only as an override.
- The measurements survive `divide` replacing the round's plan, since the pilot's plan is replaced by the whole round's.
- The coordinator spec drops its step on setting `--rate`, and says that a round's pilot takes at least one block near the full target.

## Check

A table test over the pure rule: no measurement, one, several, a small block, and another model or round.
