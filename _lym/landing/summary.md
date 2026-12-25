# Add the 32-thread round to Septim's gate times

WSL on Septim now has all 32 hardware threads of its Ryzen 9 9950X3D, in place of 16.
This change adds a round measured at 32 threads to `docs/research/farm-new-cpu-gate-times.md`, puts its answer first, and updates the report's entry in the research index.
No code or configuration changes.

| `tier2`, wall seconds | Old CPU, 16 threads | New CPU, 16 threads | New CPU, 32 threads |
|---|---|---|---|
| Lone gate, `07eeb1630` | 73.8 | 57.9 | 52.8 |
| Lone gate, `1087ffa43` | 89.4 | 57.7 | 54.4 |
| Pair of gates | not measured | 93.0 | no valid time, both failed |

- **A lone gate** is 6 to 9 % faster than at 16 threads.
  Go built with `-p=32`, so the runs did get all the threads.
- **Two gates at once** both failed `tier2` at 32 threads, seven tests each, where the pair at 16 threads passed.
  13 of the 14 failures are in packages that open file watches, so the likely cause is Linux's limit on watchers per user.
  That is not proven: Septim's limit was not read.
- **One lone gate** failed a single `internal/hubview` test that frees a port and binds it again.
- **Longest package.** `internal/gatecli` still holds a lone gate up: it runs for 38 of the 52 to 54 s, under a second less than at 16 threads.
- **Run slots.** The figures do not speak for more than two, since two do not yet pass.
- **Crashes.** No compiler crashed in the 22 calls of both rounds.

## Design decisions

- `07eeb1630` has two runs at 32 threads in place of three, so its figure is their mean.
  The failed run is left out, because a failed run skips the `lymnet` module and is shorter for that reason.
- The failed runs were not repeated: only a call with no verdict, or one that ran on another host, was to be run again.
- The report gives no time for the pair at 32 threads, for the same reason, and names every failed test instead.
- CPU seconds rose by 42 and 45 % for the same tests, probably because two threads share each core.
  The report therefore compares them only between rounds at the same thread count.
- The study stays `open`: nothing has acted on the new figures.

## Not run

`TestResearchPreamble_ListedReportsOpenWithThePreamble` in `cmd/lym`, which checks the report's preamble and its index entry, was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** docs
