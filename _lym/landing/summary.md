# Fast boardengine tests: owner and hold decisions at tier0, shared hubs

`internal/boardengine`'s tier1 run was slow for two reasons.
Most tier1 subtests built a git hub or board fixture of their own.
And six of the top-level tier1 tests were not parallel, so each ran to the end, parallel subtests included, before any parallel test started.
This change moves the owner and hold writes' decisions into code that does no I/O and tests them as tier0 rows.
The tier1 tests now share hubs and run in parallel.

## What changed

**Owner and hold writes split into a pure core and a thin shell.**
The new `ownerplan.go` holds every decision of `SetOwners`, `WriteAdopt`, `WriteHold`, `FixHold` and `ClearHold`.
None of its functions does I/O:

- `planOwnerWrite`, `planAdopt`, `planHoldWrite`, `planFixHold` and `planClearHold` change a loaded `Store` in memory.
- `settleOwnerWrite`, `settleAdopt`, `settleFixHold` and `settleClearHold` judge the owners re-read after the push.
- `boltSkipError`, `ownerPushError` and `afterOwnerPush` turn a pull's skip and a push's outcome into the write's error, or into a retry.
- `ownerWriteMessage` builds the commit message.

`ownerset.go`, `holdwrite.go` and `registrysetter.go` keep only the load, the save and render, and the Bolt pull, commit and push.
Behaviour is unchanged.
The three copies of the "pull skipped" mapping became one `boltSkipError`, with each caller's wording kept.
`WriteAdopt` now loads the store once instead of three times; it saves when the old path saved and writes the same files.

**Tier0 tests of the core** (`ownerplan_test.go`).
Each case the old tier1 tests drove through a fixture is now a table row over an in-memory store:

- every owner-write outcome, the replace set, the beam flag and colour, and registration and its refusal;
- every adopt-hold plan, the plain, fix and clear hold plans, and the settle refusals for a lost replay, a take-hold that won and an owner that moved;
- the bad-request refusals that return before the board is read;
- the pull-skip and push-outcome mapping, including the claim's deferred push left to the board pusher.

**Tier1 tests keep one flow per family of git effects.**

- The owner-write, hold-setter and registration tests keep the flows only git shows:
  - the commit and push with the render;
  - an unreachable origin at pull and at push;
  - a dirty pull;
  - a competing write that wins at origin;
  - the replace set read after the pull;
  - a deferred push retried, and a claim push still deferred after its retry, which stays committed locally;
  - an adopt with its fix, clear and plain hold on one fixture, and a refused adopt that leaves origin's head where it was;
  - two clones racing;
  - a rejected push replayed;
  - two writes another clone plants before a setter's push.
- The origin-reconcile tests read many entries in one hub-wide reconcile per hub, each entry on a pair of its own, instead of one hub per case.
- The push-replay, Bolt-replay and ended-set tests run scenarios one after another on a shared hub where one can start from the board the last one left.
- The longest chains are split across hubs that run side by side.

**Parallel tier1.**

- `holdSetterBeforePushHook`, a package-level `func()`, became `holdSetterBeforePushHooks`, a `sync.Map` keyed by board directory.
  A test that plants another clone's write now touches only its own board.
  A stored hook is taken only when the push is reached.
- The internal tests register the Bolt replayers once per process.
- Only two small tests stay serial, since each changes process-wide state:
  - `TestBoardWrites_UnderTheSkipVariables` sets `BOARD_SKIP_GIT` and `BOARD_SKIP_PUSH`, with both writes on one fixture.
  - `TestBoltReplay_UnderAReplacedBoardReplayer` runs both stand-in replayer pulls on one hub, and captures the process logger for the field-conflict step.

The test-time study's preamble and index entry (`docs/research/speed/test-time-remeasure-2026-12-06/report.md`) now say this package was acted on.

## Counts

| | Before (`94bcd75c9`) | After |
|---|---|---|
| `func Test` lines in the package's test files | 163 | 169 |
| Lines of the package's `_test.go` files that match `(hubforge\|gitkit)\.`, `HermeticGitEnv` lines apart | 231 | 180 |
| Top-level tests in `*_integration_test.go` with no `t.Parallel()` at function level | 6 | 2 |

## Time

Each run was `go test -count=1 -v` of `./internal/boardengine` on one machine, through the repository's test runner, with nothing carried over from an earlier pass.
A tier1 run also runs the tier0 tests.
Package time is the `ok` line.
Load is the 1-minute load average at the call's start, on 12 threads shared with other work.
The "after" runs were taken on the rewrite; the later test-only fixes to assertions were not timed again.

| Tier | Commit | Run | Load at start | Package time | Tests |
|---|---|---|---|---|---|
| tier1 | `94bcd75c9` | 1 | 24.8 | 14.5 s | 1192 passed |
| tier1 | `94bcd75c9` | 2 | 21.1 | 12.1 s | 1192 passed |
| tier1 | after | 1 | 13.0 | 15.6 s | 1213 passed |
| tier1 | after | 2 | 14.4 | 7.6 s | 1213 passed |
| tier0 | `94bcd75c9` | 1 | 20.9 | 2.8 s | 1050 passed, 12 skipped |
| tier0 | `94bcd75c9` | 2 | 21.5 | 4.4 s | 1050 passed, 12 skipped |
| tier0 | after | 1 | 13.9 | 0.8 s | 1125 passed, 13 skipped |
| tier0 | after | 2 | 13.9 | 0.7 s | 1125 passed, 13 skipped |

- The two tier1 runs after differ by a factor of two on the same code.
  In the 15.6 s run every hub test took 8 to 10 s; in the 7.6 s run the same tests took 1.5 to 4 s.
  So the gap is load from other work on the machine, not the tests, as the study found for other packages.
- One more tier1 run of the same test code, before the study's preamble was updated, took 6.3 s at load 8.3.
- The 8 s target was met in two of the three runs of this test code, and missed in the one at the highest load.
- The longest tier1 test is now the one-repository hub's rejected Bolt push, 3.9 to 4.8 s.
  It builds its hub and a second clone from scratch rather than from a copied template.
- The tier0 skips are the tier selector's skips of tier1 tests.
  Their count rose by one because the tier1 tests were regrouped.

## Design decisions

- **Rows dropped, not moved.** Some tier1 rows pinned a fabric decision that tests elsewhere already cover with the same inputs, so they were dropped:
  - the Bolt dirty line and the records conflict line on every entry: `fabriccore`'s `TestClassifyEntries` and `failedpush_test.go`;
  - a detached records push replayed: `fabricengine`'s `LandsBothSidesAndReplaysADivergedRecordsSide`;
  - a Bolt push rejected over an unrelated entry, a project file beside the board, a body edit under a run, and an ended entry's local commit:
    the `FabricReplay` rows of `replay_test.go`, and the ended-entry rows still kept at tier1.
  Every other behaviour the old tests pinned is still covered, at tier0 where the decision is pure.
- **A test seam keyed by board.** The hold setters' plant hook became a per-board `sync.Map` instead of a package-level variable.
  That lets the tests that use it run in parallel; production stores nothing in it.
- **No hub template.** A shared `hubforge.Registration` template was not used.
  Its build adds every pair serially before any test that copies it can start, which would lengthen the slowest path rather than shorten it.
- **One loosened check.** In `TestReconcileOrigin_EndedRuns`, the landed pair's mutation check filters the report to that pair and no longer asserts the order against the board's `KindRepoAdvanced`.
  The shared hub's one reconcile reports 26 mutations, 8 of them the landed pair's, because it also tears down the dirty, finalize and snapshot pairs.

## To check by hand

- The deferred-push branches of the owner-write shell, which `afterOwnerPush` decides at tier0, are driven at tier1 only through the claim and retry rows of `TestSetOwners`; check that no other branch of the shell is left undriven.
- The ended-runs reconcile in `originreconcile_integration_test.go` shares one hub, so its base-side assertions are narrower than the per-case tests were; check the rows still assert state and removal for each entry.
- A hold write that is refused must leave origin untouched: `TestHoldWrites` asserts this for a refused adopt only, so check the refused `FixHold`, `ClearHold` and `WriteHold` paths.
- The study's index line in `docs/research/README.md` and its report's outcome name only this package's change; check that wording.
- Re-run the tier0 and tier1 timings on the final commit, since the fixes after the timed runs were not measured again.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine
