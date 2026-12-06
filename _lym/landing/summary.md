# Research: every package's test time by tier, and the packages to rewrite

Adds `docs/research/speed/test-time-remeasure-2026-12-06/`, a fresh measure of where test time goes at commit `9a0861673`,
by the method of `test-time-measure-2026-11-27` with tier2 added, and lists it in `docs/research/README.md`.
No code changes.

The folder holds `report.md`, `calls.tsv` with the figures, load and gate slots of each of the 387 test runs,
and `packages.tsv` with every package's test, wall and slot-wait times per tier, build share, top-level test count,
fixture builder calls and slowest tests.

## What the report finds

- The fixed cost per call the November study found is gone: a tier1 call's wall less its test time fell from a median of 12.0 s to 0.79 s.
  Build now outweighs the tests in 35 of 99 tier1 packages, against 72 of 82 then.
- A call with no test costs 1.5 to 2.6 s; two `git status` runs of the worktree are 0.7 to 0.8 s of it,
  and a package whose tests use the `lym` binary pays about 3.1 s more for its build.
- Slot waits outweigh every fixed step: 46 calls waited, 2,485 s in all, the longest 357 s.
- `internal/gatecli` (tier1 50 to 127 s, tier2 102 to 144 s) and `internal/loomcli` (tier1 25 to 59 s, tier2 77 to 130 s)
  are the slowest; `internal/fabricengine`, 142 s in November, ran 19 s.
- Why the fold of `gatecli`'s and `loomcli`'s tests in `fae477c70` showed no gain:
  rigs are at most about a third of those tests' time in their quickest runs,
  while load from other work adds 6 to 9 times that bound between a test's quickest and slowest runs;
  one farm test ran 3.3 s in one run and 78.4 s in another.
- A ranked list of ten packages worth a rewrite like `internal/fabricengine`'s, each with its time now and a target,
  and a list of four cuts to the gate's fixed cost.

## Design decisions

- Every call passed `--host local`, so tier2 runs stayed on this machine and their times compare.
- The calls ran without a gate key, so `//lym:only` tests ran too; the report names the slow ones a task's gate skips.
- The per-package table in `report.md` shows the 65 packages with 3 s or more of summed wall time;
  `packages.tsv` holds all 245.
- Rig time inside a test is not in the `-v` output.
  The report bounds it from the quickest runs of the cheapest tests that build each kind of rig,
  with each slow test's rigs and checks read from its code.
- "Alone" runs of `gatecli` and `loomcli` started once no other gate slot was held;
  the machine's load from other work stayed at 18 to 38, which the report states.
- The scripts that ran the calls and derived the tables are not committed; the method section states each derivation.
- The 2026-11-27 study's preamble stays `acted-on`: this study measures again and does not change what came of that one.

## Merge danger

**Door:** two-way
**Blast radius:** docs
