# Research: time a .NET tier on the farm after the permission fix

Adds a second timing to `docs/research/farm-dotnet-live-trial.md` and updates its index entry in `docs/research/README.md`.
It repeats the trial's manual tier2 on the `lym-csharp` hub, from its `dotnet` directory,
with `lym gate test --wait --all --no-carry --tier 2` once with `--host farm` cold, once warm, and once with `--host local`.

## Results

| Run | Host asked | Ran on | Transfer | Packages sent | Tier wall | Exit | Result |
|---|---|---|---|---|---|---|---|
| F3 | farm, cold | Septim | 2.06 s | 13 | 3.29 s | 137 | no test ran |
| F4 | farm, warm | Septim | 0.0001 s | 0 | 0.32 s | 137 | no test ran |
| L4 | local | Neve | — | — | 14.1 s | 0 | 138 of 138 passed |

- `dotnet` now starts on the farm, so the earlier permission fix holds.
  The run then fails loading the runtime: `libcoreclr.so` needs `libunwind-x86_64.so.8`, which Septim does not have.
  No farm run has run a test, so no farm build or test time exists.
- The warm run sent no packages and almost no tree, so the farm keeps both between runs.
- Whether the build dominates a farm run stays open, which leaves the warm-tree question undecided.
  The one farm cost measured is the cold transfer, 2.06 s for 13 packages, against a 14.1 s local run.
- A first cold call made before Septim was connected to the hub's listener stayed on Neve and ran 138 of 138 tests in 11.1 s.
  It is not a farm figure and is noted in the report only as such.
- The report's outcome and its index entry name the missing library as the next fault.

## Design decisions

- The report records the failed farm runs as measurements rather than leaving the section out,
  since the finding that the runtime library is missing on the farm is itself the result.
- The earlier runs stay in the report unchanged; the new runs sit in their own table beside them.

## Merge danger

**Door:** two-way
**Blast radius:** docs
