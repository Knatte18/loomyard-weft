```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff in `internal/hubreconcile/ensure_integration_test.go`.

**Each changed function or branch, the case I ran, and the verdict:**

- **`staleHub` doc comment and `Registration`** (`ensure_integration_test.go:221-227`). The registration itself is unchanged and serves every caller. Case: a test copies it under parallel load. `templateFor` holds `slot.mu` and builds once (`internal/hubforge/template.go:185-206`), so one build serves every copy. Correct.
- **Removal of `newPrimeOnlyHub`.** Case: any remaining reference. The grep finds no caller left in the package. Correct.
- **`TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`** (`:940`). Case: `EnsureFailingAfterHubWideWrite` fails while pair-a is present.
  - The assertions cover the board's config files, its status, the prime's `beam.yaml`, the prime's commit count and the stamp. None of them reads pair-a, so the pair can't satisfy or hide any of them.
  - The later `Ensure` must stamp true (`:1028`), which shows pair-a doesn't hold the stamp back.
  - Correct.
- **`TestEnsure_FoldsThePrimesConfigIntoTheBoard`** (`:1043`). Case: the second walk with pair-a present.
  - `commitCount(board)` unchanged (`:1100`) and "folded into" exactly once (`:1103`) get stricter, not looser: a pair that committed or mailed would fail them.
  - `assertClean(board)` and `assertStamped(true)` still hold.
  - Correct.
- **`TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto`**, all four rows (`:1172`).
  - UnparseableFile: the error must end with the `beam.yaml` fix text. pair-a's `beam.yaml` is the template's and parses, so the error can only come from the prime. Correct.
  - MidMerge, UncommittedEdit and UntrackedFile: `assertStamped(false)` could in principle be met by the pair rather than the prime. The `Folds` test above walks the same `commitBoardBeamSettings` fixture with the same pair and stamps true (`:1087`), so the pair doesn't block the stamp. The prime is the only cause left. The assertion keeps its strength. Correct.
- **`TestEnsure_CommitsAPrimeFoldOnTheNextWalkWhenItsCommitIsRejected`** (`:1216`). Case: the ref lock is held and pair-a is present. `assertStamped(false)` at `:1248` is checked against `assertStamped(true)` at `:1264` after the lock is released, so the pair can't be what keeps the stamp absent. Commit counts read only the prime records. Correct.
- **`TestEnsure_UnpushedHubWideCommit`**, both subtests (`:1336`, `:1353`).
  - `arrangeUnpushedHubWide` Fatals unless the board gains exactly one commit (`:1297`) and the commit changes one config file besides template bases (`:1308`). A pair walk that wrote a board commit, such as a hub-event append, would fail this loudly rather than hide anything.
  - The comment that the copy comes before `boardkit.InstallReplay` is still true: `newStaleHub` runs first.
  - Correct.
- **`TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`** (`:1377`). Case: the board's config dir is removed and pair-a holds the template's config. "orch mail none" (`:1392`) gets stricter, since any move in the pair would mail and fail. Marker tracking reads the board only. Correct.

**Findings:** none. No changed test lets an assertion pass on the pair's walk, and no error path is swallowed.

Tool calls: none. Every check ran on the test file, the diff and `internal/hubforge/template.go`, all already in my inherited context.

Throwaway repositories created: none.
