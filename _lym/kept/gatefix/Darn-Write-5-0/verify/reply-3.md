# Gate fixer reply: blocked, nothing fixed

## Failure left

`gate test: the call's host is farm, and no listed peer can take tier0` (peer `septim`, no farm connected to the listener).

The cause is the test farm's connection, not the code, so no source change clears it.
I changed and committed nothing, and `git status --short` is empty.

## Runs

- `lym gate test --gate darn-guards`, run twice: the same refusal both times.
- `lym gate test --gate darn-write`, run once: the same refusal, for `tier1`.
- No test ran, so neither gate has judged this tree.

Each run reports that a start of the farm's server over SSH began and no farm has dialled since.
`lym gate status` shows `farms: []` and `up: false`.

## To clear it

Connect the farm, then run the gate again.
`lym gate status` names these ways: `lym gate farm start`, or `lym machine start` on a peer that serves as its own user.
If the farm's start log names a failed start probe, `lym farm --probe` on the farm lists the causes.
I did not run a farm start myself.

## Seen in the `darn-write` run

The diff scope falls back to the whole repository,
because `docs/research/model-bench-opus-5-6/measure.jq` is neither a Markdown file nor under a Go package directory.
This is not a listed failure.
