# Bench tier0 to tier2 on Septim with all cores and honest warm runs

Adds the report `docs/research/gate/septim-gate-bench.md` and its line in `docs/research/README.md`.
No code changes.

The earlier Septim measurement left two gaps: its warm runs were answered from Go's test-result cache,
and it used about 6 of 16 hardware threads.
The report closes both with nine timed runs of commit `37f70891c` on Septim, each on a freshly sent tree.

- A warm `tier1` run of a tree with a one-line change took 85 s at all cores.
  Neve's recorded whole-tree runs have a median of 235 s, on a shared machine at `-p=4`.
- A warm `tier1` run of an unchanged tree took 69 s at all cores and 82 s at `-p=4` and `GOMAXPROCS=4`.
  `internal/fabricengine` alone ran 65 s of either.
- Cold `tier1` splits into `go vet` 21 s, test compilation 9 s and test execution 71 s.
- A warm `tier2` run took 58 s at 1.3 cores on average, 57 s of it in `internal/loomcli`.
- `tier0` took 42 s cold and 17 s warm; sending the tree took 1.5 to 1.6 s.
- Septim would hold two four-core slots. This is an estimate from average core use, as no concurrent runs were made.
- `TestFailBatch` in `internal/websterengine` fails on a tree without `.git`, because it runs `git status` in its working directory.
  The report records it, and no fix is included.

The report also lists the ten slowest packages and tests of the warm all-cores `tier1` and `tier2` runs.

## Design decisions

- **`tier0` is measured too**, cold and warm, which makes nine runs where seven were first asked.
- **No run on Neve.** Its figures come from its existing run records.
- **No prebuilt `lym` binary on Septim**, so each test binary that needs one built it.
  Neve's `tier1` and `tier2` runs are handed one, which biases the comparison against Septim.

## Left on Septim

`/tmp/lym-1000` holds 216 KB of directories, last changed while the runs ran.

## Merge danger

**Door:** two-way
**Blast radius:** docs
