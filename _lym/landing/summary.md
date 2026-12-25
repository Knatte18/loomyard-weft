# Add three pairs and gatecli's waits to Septim's gate times

The report `docs/research/farm-new-cpu-gate-times.md` now answers two questions it had left open.
Only that report and its entry in `docs/research/README.md` change.

**Was the file-watch limit why two gates at once failed on Septim at 32 threads?**
Yes.
`fs.inotify.max_user_instances` there was raised from 128 to 512, and three more pairs ran on the same two commits.
None of the 14 tests that failed in the first pair failed again.

| Pair of gates, `tier2` | Wall s | CPU s per gate | Failed tests |
|---|---|---|---|
| 16 threads | 93 | 434 to 439 | none |
| 32 threads, limit 128 | no valid time | 565 to 629 | 7 in each gate |
| 32 threads, limit 512 | 78 | 614 to 628 | 1 in one gate of six |

The one failure is `TestUntilStop_EnvelopeCurrency` in `internal/shedverbs`.
It opens no file watch; from the code, the test races with the loop it checks.
The pairs therefore speak for two run slots at 32 threads, but they were not free of failures, and they say nothing about a third slot.

**What does `internal/gatecli` wait for in its 38 s?**
`TestPeerLinkFlows` ends last in every lone run.
It waits 14 to 19 s for units of the package's own limit on heavy process trees, and then works for 12.6 s, mostly on one-second timers.
The wait is that long because the first farms of a run must fill a shared toolchain directory first.
The report proposes three changes and makes none of them:

- fill that directory in advance, 7 to 9 s;
- raise the limit from 12 to 16 units, up to 7 s, once its peak memory is measured;
- let a test shorten the timer, up to 7 s.

## Design decisions

- The new figures are added to the existing report, and its opening and next steps are rewritten to match them.
- The times come from the output of runs already made.
  The causes are read from the code, and the savings are worked out rather than measured; the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
