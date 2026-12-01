```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the decision record and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds these points, and the record has no `Added after Discussion` entries:
- G1: re-judge only the runs whose files or refs changed.
- G2: reuse one repository handle per tick.
- G3: read the board once per tick.
- G4: profile first to split the cost.
- G5: count the wake a spawned pass's exit causes (since `ce54d6a2f`).

**Per change:**
- C1, the watch reports which runs changed (`internal/beamcli/dobbywatch.go`: `watchedDir`, `forward` records the slug, `take`; `Deps.Watch` gains a third result; `WatchChanges` type): traces to G1.
- C2, the narrowed listing (`internal/dobbyengine/passes.go` `listRuns`/`mergeListing`; `loop.go` `listingKept`, `d.changed`, the `!scheduling` reset; the `Deps.RunsOf` seam): traces to G1. Its pass-exit naming through `d.exitsRead` traces to G5.
- C3, `battencli.DobbyRunsOf`, with `battenRunsWhere` taking slugs and `beamcli` wiring `RunsOf`: traces to G1.
- C4, `pairteardown.RunListing` (one board-entries, owners and identity reading per listing; the caller's parent cache): traces to G3.
- C5, `dobbyengine/doc.go` and `pairteardown/doc.go` paragraphs: forced by C2 and C4.
- C6, test signature updates in `loop_test.go`, `loop_worktreegone_test.go` and `dobbypairanchor_test.go`: forced by C1.
- C7, new tests in `passes_test.go`, `dobbywatch_test.go` and `runread_integration_test.go`: forced by C1, C2 and C4.
- C8, commit 11a625a49, comment rewraps in `dobbyreads.go`, `passes.go` and `pairteardown/doc.go`: forced, as it touches only comments C2–C5 added.
- C9, `gatecli/farmrun_integration_linux_test.go` (commits 5007da2cb and 9ffa17111): `callEnv` now clears inherited `LYM_` variables, an `awaitState` wait for the farm's connection was added, and a failure message was widened. This traces to no goal point. No `Pattern-Departure:` trailer explains it. The summary's only justification is that "the verification of this change needed" it.

**Per decision:**
- G1: built by C1, C2 and C3.
- G2: no change builds it. The summary's "Design decisions" says repository handles are not shared, "left for a measured follow-up".
- G3: partly built by C4. One board reading per *listing*, not per tick. `DobbyRunsOf` still runs its own `boardengine.ReadTasks(geom.BoardDir)` beside the listing's own `ReadTasks(fabriclayout.BoardDir(prime.HubPath))`, so a listing reads `board.json` at least twice. Owners are also read from `board.json` (`ReadOwners`). The tick's other steps keep their own board loads.
- G4: no change builds it. The summary says "The cost was not profiled first", and no commit or doc carries before or after figures.
- G5: built by C2 (`exitsRead` names the run; a test row covers it in `passes_test.go`).

**Findings:**

1. MEDIUM, scope. Location: `internal/pairteardown/runread.go` `NewRunListing` / `internal/battencli/dobbyreads.go` `DobbyRunsOf`. G2 is not built: the Goal's "reuse one repository handle … per tick" gets no change, so `gitrepo.New` per read stays. Evidence: decision-record `## Goal` ("reuse one repository handle and one board read per tick"); `_lym/landing/summary.md` "Repository handles are not shared across a tick's reads … left for a measured follow-up". No parent entry records that deferral.
2. MEDIUM, scope. Location: `_lym/landing/summary.md` / the commits of the range. G4 is not built: the Goal's "Profile first to split the cost" was skipped, and no before or after figures exist for the narrowed tick. Evidence: decision-record `## Goal`; summary "The cost was not profiled first: the process has no CPU profile hook". No `Added after Discussion` entry waives it.
3. LOW, scope. Location: `internal/battencli/dobbyreads.go` `DobbyRunsOf` (the `boardengine.ReadTasks(geom.BoardDir)` call beside `pairteardown.NewRunListing`). G3 is only partly built: the listing reads the board's entries twice, once in `DobbyRunsOf` and once in `RunListing`'s own `ReadTasks`. It also reads the owners from the same `board.json`, so the Goal's one board read per tick is not met. Evidence: diff 001 lines 79–83, `runread.go` `NewRunListing` `entries := sync.OnceValues(... boardengine.ReadTasks(boardDir))`, and `ownerset.go:401` `ReadOwners` reading `board.json`.
4. LOW, scope. Location: `internal/gatecli/farmrun_integration_linux_test.go` (`callEnv`, `lymVariablePrefix`, the `awaitState` line in the prebuilt identity subtest). These changes trace to no goal point and carry no `Pattern-Departure:` trailer. They are test-isolation fixes in an unrelated package, justified only by the change description. Evidence: diff 004; commit 5007da2cb's and 9ffa17111's messages; `git show --stat` shows they touch only this file.

**Tool calls:**
- `git show --stat` of 11a625a49, 9ffa17111 and 5007da2cb, to map each subject-only commit to its files; the context held the range's combined diff, not each commit's file list.
