```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test that would fail if it broke.

**Behaviours and the tests that pin them**

1. **The listing tells the orch of a refused value** (`Runs` seam, `dobbydeps.go:432-438`): pinned by `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` (`dobbynoticestamp_integration_test.go:270-295`). Before the fix `Runs` posted nothing, so the `want` of one refusal mail fails. It would fail without the fix.
2. **`stamp` now calls `level`, with the same stamped line and refusal-before-first-mail order**: pinned by `TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy`. The refactor keeps every row and assertion: the same `want` sequence, the superseded check moved into `postedMails`, the journal count and the `refusalPrefix` literal. No assertion was dropped or widened.
3. **The episode rules for each read** (once per episode, a successful read ends it, a failed read with no refusal keeps it, a failed post is tried again): pinned by `TestRunAutonomyStamps_PostsARefusalOncePerEpisode` (`dobbyautonomystamps_test.go:13-54`). `level` reaches these rules through `tellRefusal`, which the diff leaves unchanged.
4. **The listing reads through the dobby's one shared `autonomy` instance**, so repeated listings, and a listing followed by a stamped mail, post no repeat refusal: no test pins this. The new test calls `deps.Runs()` once. A wiring that built a fresh `runAutonomyStamps` per listing, or read the level outside the shared `told` map, would still pass every test, yet post the refusal on every tick.
5. **A listed run with a value that reads posts nothing**: covered indirectly. The `PrimeDobbyOn`, `BeamDobbyOff` and `PrimeDobbyUnattended` rows of the stamp test go through the same `level`/`tellRefusal` path and assert no refusal mail.
6. **A failed listing (`DobbyRuns` error) reads no level**: the loop runs over a nil slice, so nothing can break here and no test is needed.

**Findings**

- **LOW, `design`**, `internal/beamcli/dobbynoticestamp_integration_test.go:287-294`: the new listing test lists the run once, so nothing pins that repeated listings share the stamps' refusal episode. The summary's claim that "a tick-by-tick read adds no repeat mails" goes untested at the seam that makes it true.
  - Evidence: `dobbydeps.go:390-392` and `:432-438`, where the listing and the stamps share `autonomy`; the test's single `deps.Runs()` at `:287`.
  - Fix: call `deps.Runs()` a second time, then post one stamped mail such as `deps.RunWatch.Post`. Assert the log still holds the one refusal mail, followed by the watch line stamped `false`.

Tool calls:
1. I searched the `beamcli` tests for uses of `runAutonomyStamps`, `tellRefusal` and `Runs()` to find existing coverage of the episode and the listing; my context had only the diff and production code.
2. I read `dobbyautonomystamps_test.go` and the existing listing test in `dobbydeps_integration_test.go`, around line 300, to see what they assert; neither was in my context.
