# Bound testtiming -redundancy memory and run one at a time

`go run ./cmd/testtiming -redundancy` builds each package's coverage binary over every package of the module and runs each test alone.
`testcover.RunAlone` kept the whole parsed profile of each run in its result,
zero-count blocks and a file string per block included,
and `measurePackage` held one result per test until it judged the package.
Memory so grew with the package's tests times the module's blocks:
a run over `./internal/loomcli` grew to 6.8 GB, filled the machine's swap and hung it.

## What changes

- `testcover.ReadCoverage` replaces `ParseProfile`, `CoveredPositions` and `PackageBlocks`.
  It streams the profile and keeps only the covered blocks, each as its `int32` index in the profile's block order,
  in two sorted sets: the module-wide one and the measured package's own.
  `RunResult.Coverage` holds them in place of `RunResult.Profile`,
  and `RunAlone` takes the measured package's import path to split them.
- `BlockSet` is now that sorted index slice, and `Judge` compares the index sets by binary search.
  The verdicts are unchanged.
- A `-redundancy` run takes a machine-wide file lock, `testtiming/redundancy.lock` under the per-user lym state directory, before its gate slot.
  A second run on the same machine prints that it waits and starts once the first ends.
  It holds no gate slot while it waits.

## Design decisions

- The report keeps its "Contained module-wide" column.
  Keeping only the package's own blocks would have dropped it.
  The indices cost 4 bytes per covered block per test.
- Indices compare only between runs of one coverage binary.
  The binary's profiles list the same blocks in the same order, and each package's runs share one binary.
- The lock path comes from new `lymdirs` names, and `pattern/PATTERN-lym-files.md` lists the directory among the machine-wide state.
- The lock has no test of its own: it is a blocking acquire of the `lock` package, whose tests hold its behaviour.

## Check by hand

The change was not measured on a real redundancy run.
Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/loomcli` and watch its resident memory stay bounded.
Start a second one meanwhile and check that it reports it is waiting.

## Merge danger

**Door:** two-way
**Blast radius:** testtiming
