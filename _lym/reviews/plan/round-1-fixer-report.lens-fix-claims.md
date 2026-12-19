```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD.

1. **MEDIUM. Card 15 (`15-farm-cut.md`), line budget: "The other uncited callers of `serve_test.go`, `connection_test.go` and `update_test.go` that step 2 judges hold about 435".** The figure is wrong: it is about 340.
   - The 435 includes `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (95 lines). That test is in `update_integration_linux_test.go:53`, not in any of the three named files.
   - The other eight candidates come to 340. With the 174 lines of the four named callers, that is about 514 against "removes at least 500", so the bar is reachable only if nearly every candidate is deleted.

2. **MEDIUM. Card 6 (`06-drift-cut.md`), step 2: the four producer tests "each already drives its producer over the rig's fixtures, so no card rewrites them".** This is false for `TestJudgementGate`.
   - It builds `Deps{Paths: NewPaths(t.TempDir())}` itself and calls `NewJudgementGate(d)` (`internal/driftengine/judge_test.go`). It uses no rig fixture.
   - D4 says each producer's existing test, judge included, "becomes its flow over the rig". With the old card 5 removed, no card does that for this test.

3. **LOW. Card 10 (`10-farm-root-rules.md`): the new `weighFacts` subtable contradicts the sentence above it.**
   - That sentence still says the functions' table "holds only what its subtests do not reach".
   - The added rows cover branches that, by the card's own closing line, "the existing subtests keep reaching ... through `scheduler.weigh`".

4. **LOW. Overview, Aggregate goal: "The added and removed figures are estimates, made from the sizes of the test functions on the unchanged tree".** The "added" figures (120, 380, 340, 190, and beamcli's net 390) cannot come from function sizes on the unchanged tree. They are guesses about code not yet written. The cut cards repeat this, and state them as "at most".

5. **LOW. Card 33 (`33-beam-cut.md`): "Kept by name: the tests of step 3, the two rule tables and the four flows".** The list leaves out the four tests step 2 of the same card keeps a wiring row of, such as `TestHubIntakeDeps_ReadsTheBoard`.

The other claims I checked against what the context shows hold: the `sessionDeadline` minute, the invisibility of `testMachine` from package `farmserve`, the `s.trimmed` consumption reports, the backup probe loop, cmd/lym's 915 lines and fifteen removed tests, and the 174, 690 and 189/183/77 line figures.

Tool calls: none.
