# Measure landing gates on Septim's new CPU

Septim's Ryzen 7 9800X3D was replaced with a Ryzen 9 9950X3D on 2026-12-25.
This change adds a report, `docs/research/farm-new-cpu-gate-times.md`, that says whether landing gates got faster, and lists it in the research index.
No code or configuration changes.

The report compares `tier2` of `lym gate test --gate finalize` on two landed commits with the runs recorded on the old CPU.
WSL2 on Septim gives the farm 16 of the new CPU's 32 threads, as many as the old CPU gave, so both sides ran at 16 threads.

| Commit | Wall s, old | Wall s, new | CPU s, old | CPU s, new |
|---|---|---|---|---|
| `07eeb1630` | 73.8 | 57.9 | 535 | 412 |
| `1087ffa43` | 89.4 | 57.7 | 529 | 410 |

- **Noise.** The new figures are medians of three runs, all between 57.4 and 58.4 s.
  The fastest of 22 passed runs on the old CPU from 2026-12-24 on took 67.9 s, and their median is 95.7 s.
- **Two gates at once.** They took 93 s together, against about 116 s one after the other.
- **Longest package.** `internal/gatecli` runs for 39 of a lone gate's 58 s, so it probably holds the gate up more than CPU does.
- **Stability.** No `tier2` test failed and no compiler crashed in twelve calls, about 15 minutes of load.

## Design decisions

- The report covers 16 threads only. Raising `processors` in Septim's `.wslconfig` restarts WSL and is the operator's choice, so it is the report's first next step.
- The old wall times are single runs, so the report calls CPU time the firmer figure.
- The old gate records hold no commit or tree. The report says so and compares the tests by name instead:
  they are identical on `1087ffa43`, and on `07eeb1630` three tests that were skipped now run.
- `tier4` failed in every call and is not compared.
  The forced `--host farm` ran its two GitHub tests on Septim, where a run cannot look up `api.github.com`; in the old gates it ran on Neve.

## Not run

`TestResearchPreamble_ListedReportsOpenWithThePreamble` in `cmd/lym`, which checks the new report's preamble and its index entry, was not run.

## Merge danger

**Door:** two-way
**Blast radius:** docs
