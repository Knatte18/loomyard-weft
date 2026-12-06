# battencli tests share hub templates and test two decisions at tier0

`internal/battencli`'s tier1 tests each copied a hub and added their pairs to it row by row, so the package spent its time building fixtures rather than testing.
This change cuts that fixture work and moves the decisions that need no repository to tier0.
It does not reach the 10 s tier1 target; see the measurements below.

## What changed

- **Hub templates shared across rows.**
  `hubtemplates_integration_test.go` declares package-level `hubforge.Registration`s for the start states several tests or rows share:
  - the pair `subject`, which every `DobbyRuns`, `DobbyViewReader` and `HubSlots` row starts from;
  - the pairs `alpha` and `beta` of the catch-up, its push step and the wired pusher test;
  - `task1`, and `task1` with its bench pair, for the teardown push tests;
  - the three leftover pairs;
  - `gone-pair`.
  Each template is built once per test binary and copied per row, in place of a pushed `AddPair` per row.
  The other `readopt` subtests copy the closed one-pair shape, and the notice, arbiter and run-slug tests copy `beamTemplate`.
  `TestCancelCmd_RemoveRefusesFromInsideTheBeam` becomes a subtest of `TestVerbs_RunFromABeam` over the same hub.
  `hubforge.AddPair` call sites in the package's tests fall from 68 to 34.
- **A small serial phase.**
  Go runs every top-level test that does not call `t.Parallel` before any parallel test resumes, so a template built there delays the whole package.
  The serial catch-up and pusher tests copy `alphaBetaHub`, so the serial phase builds three templates:
  the closed `.` shape, `alphaBetaHub`, and `beamTemplate`, which `TestNotifyRunParent_CarriesTheRunsAutonomy` copies through `noticeHub`.
  The catch-up's reads that register no machine (a run's fetch, the run slugs, the launcher) move to `TestHubCatchUpReads`, which runs in parallel.
  `TestHubCatchUp` stays serial, since registering this machine writes the per-user machine file the process shares.
- **Decisions at tier0.**
  - `statusRunView` (`runviewstatus.go`) derives the view fields a run's batten status and pause coverage alone decide:
    history length and repeats, reason, pause and hold times, stop time and pause refusal.
    `dobbyRunViews` calls it, and `TestStatusRunView` pins those readings as table rows.
    Five hub-backed `DobbyRuns` rows that pinned only those fields are gone.
    `lastRepeats` and `newestEntryAt` move with it.
  - `slotPrecheckOf` (`dobbyreads.go`) judges from a run's board entry and status state alone whether it is left out,
    needs its driver lock held, or is open to the owner and parked judgments.
    `HubSlots` calls it before it reads any lock or owner, and a tier0 table in `hubslots_test.go` pins its rows.
    `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone` keeps one counting row and one leave-out row
    over run files and a board in a temp directory.
    The hub-backed `TestHubSlots` keeps the rows that need a pair: counted runs, the prime's cap and parked runs.
  - A live pause record's coverage (covered, since when, with the hold) is still pinned through a hub-backed `DobbyRuns` row.

Every behaviour the removed rows pinned is still asserted, at tier0 where no repository is needed and at tier1 otherwise.

## Design decisions

- Two production decisions moved into functions that do no I/O: `statusRunView` and `slotPrecheckOf`.
  `HubSlots` keeps the reads of the driver lock, the owner and the parked judgment, each only for a run the precheck leaves open,
  so its read order and warnings stay as they are.
  The owner and parked rules stay inline in `HubSlots`, because each needs a read to decide.
- The tier1 target is not met, and the package's remaining time is fixture work that the shared templates only reduce.

## Measurements

Each run executed the tests of `./internal/battencli` at tier 0 or tier 1, as the repository's test tiers define them,
with `-count=1 -v` on one machine of 12 threads.
The load is the one-minute `/proc/loadavg` figure at the call's start.
A test time is the package's `ok` line, and the wall is the call's own, build included.
A tier1 run also runs the tier0 tests.

| Side | Commit | Tier | Test time | Wall | Load |
|---|---|---|---|---|---|
| before | `281edd55b` | 0 | 2.07 s | 11.5 s | not read |
| before | `281edd55b` | 0 | 1.18 s | 3.0 s | 24.3 |
| before | `281edd55b` | 1 | 14.93 s | 16.5 s | 24.3 |
| before | `281edd55b` | 1 | 25.20 s | 26.3 s | 20.2 |
| after | `73711cf82` | 0 | 0.74 s | 5.2 s | 43.4 |
| after | `73711cf82` | 0 | 1.15 s | 2.8 s | 42.2 |
| after | `73711cf82` | 1 | 18.14 s | 19.5 s | 42.5 |
| after | `73711cf82` | 1 | 23.92 s | 25.4 s | 37.9 |

- The after rows are the last commit that changed production code; the commits after it change only tests and comments.
  The final commit has no two-run measurement of its own.
  The machine's load was about twice as high during the after runs as during the before runs; its effect on the figures is unknown.
- Two runs between the before and after commits are left out of the table.
  One, at `4b9917821`, failed only the new tier0 `HubSlots` rows, whose temp board then lacked its default `beam.yaml`; `00a926db4` fixes that.
  The other, at `00a926db4`, showed the serial-phase delay that `3f2519be7` removes.
- The spread between runs on this shared machine is wider than any difference between the sides, so these figures show no speed-up.

## To check by hand

- The 10 s tier1 target is unmet: the after figures above are no faster than the before figures within their spread.
  Re-measure both tiers on a quiet machine before judging the change's speed.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
