```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the Goal point that asks for it, and each Goal point to the changes that build it.

**Per change:**
- **C1. Narrow tests in `ensure_integration_test.go` merged into broad flows:** traces to **G1** ("narrow tests over real processes or repositories become a few broad flow tests"). The flows are `TestEnsure_StaleWalk`, `SkipsAMidMergeWorktreeAndRetries`, `WalksPairsThatComeAndGo`, `AFailedBoardWriteIsRestoredAndCommittedLater`, `MovesTheHubsBeamSettingsIntoThePrime`, the `UnpushedHubWideCommit` subtests and `WithoutANotifierOrAWorkingSeam`.
- **C2. `reinterpret_integration_test.go` deleted:** traces to **G1**. Its cases are folded into C1, C4 and the account-letter and cross-module flows.
- **C3. New `errors_test.go` with tier-0 rows for the failure message and `EnsureOrWarn`'s warning:** traces to **G2** ("a rule that needs its corners tested moves into a pure part tested by table rows at tier 0").
- **C4. `testmain_integration_test.go` installs heddle's seam and the test-only reinterpretation once, and adds `unmarkReinterpretation`:** forced by C1 and C2. Shared fixtures and parallel flows need process-wide state set once.
- **C5. Reinterpretation fixtures added to `accountletters_integration_test.go` and `ensure_crossmodule_integration_test.go`:** traces to **G1**. These are the reinterpretation cases folded into existing flows instead of hubs of their own.
- **C6. New helpers (`removeStamp`, `assertStamped`, `writeFile`, `assertMailed`, `linesHolding`, `assertConfigDirClean`, `assertRendered`, `removeRenderedFiles`) and moved ones (`readOrEmpty`, `commitTemplate`, `lastWriteCommitFiles`, `fakeRewrite`, `fakeMarkerRel`):** forced by C1, C2 and C5.
- **C7. Commit `63530d94e`, comment wrapping:** forced by the comment lint on the comments C1 to C5 changed.

**Per Goal point** (the record has no `Added after Discussion` entries):
- **G0. The cut applies to `internal/hubreconcile` and `internal/farmlisten`, one after the other:** C1 to C7 build the hubreconcile half. `internal/farmlisten` has no change. That fits G1 and G2 as worded: its tier-1 tests are already three broad flows (`TestCallerToolchain`, `TestServerDialsTheNextCandidateAndFollowsAMovedListener`, `TestSocketWithAFarm`), and its corners are already tier-0 table tests. So I raise no finding.
- **G1. Narrow tests become broad flows through the exported API:** built by C1, C2, C4 and C5.
- **G2. Rules with corners move to a pure part tested at tier 0:** built by C3.
- **G3. Tier-1 time measured with `--host local`, three runs before and three after:** this is a process step, not a diff change. The description gives three before and three after for hubreconcile. Farmlisten has three before runs only. Its code is unchanged, so its after runs would measure the same tree.
- **G4. The `package_budget_exempt` row lowered or removed, and reported to the orch:** by the Goal's own words the orch edits the row from the prime, so no diff change is due. The description recommends removing both rows.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does. No Goal point that a diff can build is left unbuilt, and no commit carries a `Pattern-Departure:` trailer, so none needed judging.

Tool calls: none. Throwaway repositories created: none.
