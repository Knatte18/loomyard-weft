```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that would fail if it broke, and checked whether the new tests are narrow ones a broad test could hold.

**Per critical behaviour, the test that pins it**

1. **`Replayer.Claims` claims `ORCH.md`, so a replayed Bolt commit carrying `ORCH.md` goes through heddle's by-entry merge instead of a conflicting replay:** none.
   - `TestReplayer/NameAndClaims` (`internal/heddleengine/replayer_test.go:76-82`) asserts `heddle.json` and `HEDDLE.md` only.
   - Its message still says "claim exactly heddle.json and HEDDLE.md".
2. **`Replayer.Apply` re-renders `ORCH.md` from origin's merged store, so a commit's own copy never lands:** none.
   - `TestReplayer/CommitsOwnOverviewNeverLands` (`replayer_test.go:193-226`) covers `HEDDLE.md` alone.
   - The tests install no orch role reader, so `RenderOrchPrompt` returns false at `orchprompt.go` and the `ORCH.md` branch of `Apply` never runs in any test.
3. **`Apply`'s `Empty` now also depends on `orchRendered`:** none for the `ORCH.md` term, for the same reason (no reader installed).
   - The `HEDDLE.md` term is pinned by `TestReplayer/CommitWithNoEntryChangeWritesNoStoreAndIsEmptyOnceTheOverviewStands` (`replayer_test.go:157-167`).
4. **The reconcile walk renders `ORCH.md`, and snapshots and restores it on a failed reconcile:** none.
   - The hubreconcile integration tests install no reader, so `renderHeddleFiles` never writes `ORCH.md` there.
   - `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` (`ensure_integration_test.go:835-910`) pins only the overview.
   - Not critical: `ORCH.md` is a derived, read-only file that the next walk or heddle write renders again. No finding.
5. **`roleValues` refactor (`RenderRoleFile` output unchanged, unpointed-marker condition included):** pinned by the request-set table in `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` (`internal/orchengine/prompt_test.go:116-170`), which has `NoRequest`, `CodeReview`, `DriftAndRows` and `NilSeamsReadEveryRequest` rows.
6. **`listedSideFiles` lists every on-demand file once, with its event:** pinned by `TestHubRole_ListsEverySideFileWithItsEvent` against the real role.
7. **`writeChanged` extraction (an unchanged file is not rewritten):** pinned by `TestRenderOverview` for the overview, and by the second-render assertion in `TestRenderOrchPrompt`.

**Narrow tests a broad test could hold**
- `TestRenderOrchPrompt` and `TestHubRole_ListsEverySideFileWithItsEvent` cover separate behaviours in separate packages from the existing `TestRenderOverview` and `TestRenderRoleFile_*`. No redundancy found.

**Findings**

- **MEDIUM · design** · `internal/heddleengine/replayer.go` (`Claims`, and `Apply` after the overview render)
  - Summary: no test catches a break in the replayer's `ORCH.md` handling: claiming it, or re-rendering it from origin's merged store so a commit's own copy never lands.
  - Why it matters: a dropped claim, or the commit's stale copy landing, would conflict or corrupt a Bolt replay.
  - Evidence:
    - `internal/heddleengine/replayer_test.go:79-81` asserts only `heddle.json` and `HEDDLE.md`.
    - `replayer_test.go:193-226` has no `ORCH.md` row.
    - The tests install no `OrchRoleReader`, so the `orchRendered` branch never runs.
  - Fix: extend `TestReplayer/NameAndClaims` to assert `Claims("ORCH.md")` and to reject `sub/ORCH.md`. Add an `ORCH.md` file to `CommitsOwnOverviewNeverLands`, with a reader installed through `InstallOrchRoleReader` (restored via `t.Cleanup`), and assert that origin's render replaces the commit's copy. That subtest then cannot run in parallel; say why in a comment.

No throwaway repositories created.

Tool calls:
1. grep of the heddleengine replayer, overview and boltreplay tests, the hubreconcile integration tests and the orchengine test names: the manifest listed these files but not their contents.
2. Read of `prompt_test.go:116-170` and `replayer_test.go:70-84,193-226`: needed to see the role-render table rows and the replayer's claims and own-overview assertions.
