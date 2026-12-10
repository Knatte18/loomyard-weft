# Deep analysis of why gatecli, loomcli and cmd/lym tests stay slow

`test-speed-deep-analysis` · Task · research, gate, loom, testkit · starting · Worktree-Create

## Aim

Find out why the slowest test packages stay above their targets after several rounds of cuts,
and what redesign would bring each under its target, before any run changes their tests.
This run changes no code and no test: it lands one report under `docs/research/speed/`.

## What is known

- [test-speed-remeasure-2026-12-07](docs/research/speed/test-speed-remeasure-2026-12-07/report.md):
  15 of 19 package and tier rows were cut beyond their spread,
  but `internal/gatecli` misses at tier1 (34 to 35 s against 20 s) and tier2 (38 to 51 s against 30 s),
  and `internal/loomcli` at tier1.
- [loomcli-tier1-remeasure-2026-12-07](docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md):
  cutting waits and splitting flows did not meet 15 s;
  the package is bound by its tests' total work, and the queued-Finalize and Finalize index-row flows hold about half of it.
- [test-time-remeasure-2026-12-06](docs/research/speed/test-time-remeasure-2026-12-06/report.md):
  folding gatecli's and loomcli's tests into fewer broad ones (`fae477c70`) showed no gain,
  and `cmd/lym` took 34 to 36 s at tier1, with no change acted on since.
- What worked: `internal/fabricengine`'s redesign moved its rules into `internal/fabriccore`, tested at tier0,
  and left a few broad flow tests over shared rigs
  ([fabric-engine-redesign-2026-12](docs/research/speed/fabric-engine-redesign-2026-12.md)).

## The packages

`internal/gatecli`, `internal/loomcli` and `cmd/lym`.

## What the report answers, per package

1. Where the time goes now, test by test and inside the slowest tests:
   hub and pair setup, git processes, `lym` binary builds and starts, farm work, waits, and the test's own checks.
   Read it from the code and from the calls below, never guessed.
2. Why each earlier cut on it gained little, naming the commit and the cause.
3. Which behaviours its tier1 and tier2 tests check, grouped, and for each group whether its decisions could move to a pure core tested at tier0,
   as fabric's did, and which checks truly need a live hub, pair or farm.
4. A redesign that meets the target: what moves where, which flows remain and what rig they share,
   with the saving estimated from the measured times, and what coverage is lost, if any.
5. For `internal/gatecli`: what its farm tests cost, and the options for them,
   such as running them only in the landing gate or in an `upkeep` gate, with what each loses.
   The operator decides between them; the report recommends one.

End with a ranked list of the redesigns by time saved per task gate, each sized as darn, or motif when it would split into three or more tasks.

## Limits

- No change outside the report and its data files; no test, test helper or production code is edited.
- At most 24 gate calls in total, `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`,
  from this worktree, one at a time in the foreground:
  per package at most two tier1 calls and two tier2 calls, plus at most 12 calls that run one test or one group with `-run`.
- Record the 1-minute load from `/proc/loadavg` before each call, and every call's figures in a `calls.tsv` beside the report.
- The writer runs every call itself from its pane; no host-shell program, no farm pairing.
