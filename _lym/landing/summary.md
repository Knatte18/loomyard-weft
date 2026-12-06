# battencli tests share hub templates and test two decisions at tier0

`internal/battencli`'s tier1 tests each copied a hub and added their pairs to it row by row, so the package spent its time building fixtures rather than testing.
This change cuts that fixture work and moves the decisions that need no repository to tier0.
It does not reach the 10 s tier1 target; see the figures below.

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
- **Stamped copies.**
  Every verb first runs the hub config reconcile, which walks the whole hub when the build stamp does not name the running build, and a fresh copy carries no stamp.
  `copyHub` and `copyRegistered` write the copy's stamp for the running build, so that walk is skipped on hubs the test binary's own build made.
  The two tests of that reconcile, `TestArm_StaleStampReconcilesTheHubBase` and `TestBattenIntegration_RunReconcilesTheHubBeforeAndThePairAfterCreating`, keep unstamped copies.
- **A small serial phase.**
  Go runs every top-level test that does not call `t.Parallel` before any parallel test resumes, so a template built there delays the whole package.
  The serial tests now copy one template, `alphaBetaHub`.
  The catch-up's reads that register no machine (a run's fetch, the run slugs, the launcher) move to `TestHubCatchUpReads`, which runs in parallel.
  `TestHubCatchUp` stays serial, since registering this machine writes the per-user machine file the process shares.
- **Decisions at tier0.**
  - `statusRunView` (`runviewstatus.go`) derives the view fields a run's batten status and pause coverage alone decide: history length and repeats, reason, pause and hold times, stop time and pause refusal.
    `dobbyRunViews` calls it, and `TestStatusRunView` pins those readings as table rows.
    Five hub-backed `DobbyRuns` rows that pinned only those fields are gone.
    `lastRepeats` and `newestEntryAt` move with it, and `dobbyreads.go` shrinks from 1000 to 958 lines.
  - `HubSlots` judges a run it leaves out before reading that run's records, so `TestHubSlots_LeavesOutARunThatHoldsNoSlot` runs its seven leave-out rows over run files and a board in a temp directory.
    The hub-backed `TestHubSlots` keeps the six rows that need a pair: counted runs, the prime's cap and parked runs.

Every behaviour the removed rows pinned is still asserted, at tier0 where no repository is needed and at tier1 otherwise.

## Design decisions

- No production decision function was split beyond `statusRunView`.
  `HubSlots`' leave-outs reach tier0 through a temp-dir prime with known parents, as `DobbyTasks`' tier0 tests already do, so its read order and warnings stay as they are.
- The stamp helper writes the same stamp the reconcile writes, built from `hubreconcile.BuildKey`, rather than changing `hubforge`, whose other users may rely on the first verb's walk.

## Measurements

Each run was `lym gate test --wait --no-carry --host local --tier <n> ./internal/battencli -- -count=1 -v` on one machine of 12 threads.
The load is the one-minute `/proc/loadavg` figure at the call's start.
A test time is the package's `ok` line, and the wall is the call's own, build included.
A tier1 run also runs the tier0 tests.

| Side | Commit | Tier | Test time | Wall | Load |
|---|---|---|---|---|---|
| before | `281edd55b` | 0 | 2.07 s | 11.5 s | not read |
| before | `281edd55b` | 0 | 1.18 s | 3.0 s | 24.3 |
| before | `281edd55b` | 1 | 14.93 s | 16.5 s | 24.3 |
| before | `281edd55b` | 1 | 25.20 s | 26.3 s | 20.2 |
| after | `00a926db4` | 0 | 1.73 s | 8.7 s | 19.1 |
| after | `00a926db4` | 0 | 1.85 s | 5.6 s | 22.3 |
| after | `3f2519be7` | 1 | 16.13 s | 24.1 s | 16.9 |
| after | `3f2519be7` | 1 | 30.77 s | 32.6 s | 15.5, rising to 23.8 |

- The tier0 tests are the same at both after commits.
- Two runs between those commits are left out of the table.
  One, at `4b9917821`, failed only the new tier0 `HubSlots` rows, whose temp board then lacked its default `beam.yaml`; `00a926db4` fixes that.
  The other, at `00a926db4`, showed the serial-phase delay that `3f2519be7` removes.
- Summed over the top-level tests, the before runs took 46.8 s and 65.9 s, and the final runs 46.6 s and 158.7 s.
  In the last run every test slowed together: the four `TestCancelIntegration_*` tests that take the pair shape took 13 to 15 s each, against 2 to 4 s in every other run.
- The serial phase, the summed time of the top-level tests without `t.Parallel`, took 8.5 s and 15.9 s before, and 9.1 s and 11.5 s in the final runs.
- The spread between runs on this shared machine is wider than any difference between the sides, so these figures show no speed-up, and the 10 s target is not met.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
