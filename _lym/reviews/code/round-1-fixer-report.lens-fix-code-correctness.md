```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the F1 and F3 code changes for correctness (inputs, failure paths, callers, tests failing with the defect in place).

**Findings**

1. **LOW**: `internal/loomcli/pawlwiring.go#dropForkedAccounts` (the new commit-without-forked-keys path) has no test that catches the F1 defect.
   - With `if len(forked) == 0 { return nil }` restored, `TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith` would still pass. Its first `MarkBeam` always finds both keys forked and commits in the same call, and its second runs on a marked pair. I traced this and did not run it.
   - The case broke before (it is review finding F1), and a break leaves the parent's account keys committed on the beam's records branch. That meets the rubric's exception for a missing test.
   - A row would cover it: put the pair in the after-failed-commit state (worktree `beam.yaml` with the keys removed but uncommitted, pair unmarked), run `MarkBeam`, and assert that the records `git status --porcelain` is empty and that `HEAD:_lym/config/beam.yaml` lacks both keys.
   - The fixer's brief limits new tests to coverage-gap findings, so the fixer has to weigh that against the rubric.

2. **LOW** (minor): the same function's commit subject, "loom: drop the accounts the beam %s forked with from its beam.yaml", is now also used when `forked` is empty.
   - Input: an unmarked pair whose parent set neither key, with an uncommitted `autonomy` edit in its `beam.yaml` (or the file deleted, since `AnchoredPathHasContent` still matches a tracked deleted file).
   - The call commits that change under a subject claiming an account drop that never happened. I did not establish whether any normal flow leaves `beam.yaml` dirty in an unmarked pair.

**Traced with no defect**

- **F1, commit failed then re-run:** `forked` is empty, the file has content, and the commit lands.
- **F1, other inputs:**
  - A clean unmarked pair commits nothing, because `StageAndCommit` finds no staged diff.
  - With no `beam.yaml`, `present` is false and the function returns nil.
  - A marked pair or one with no origin record still returns early.
  - An `Unset` or `AnchoredPathHasContent` error halts the row, and a re-run retries.
- **F3:** `BeamRecord` is wired only for the pawl recipe, including through `memberLandingDeps`, which passes the member's seed recipe. `configChangeNotice` runs only on the caller's own deps. A task landing therefore names both account keys and a beam landing leaves them out. `worktreeOwnBeamKeys` was removed along with its one use.
- **F3 tests:** the fixer's two red checks showed the beam row and the task row each failing with its half broken.

Tool calls:
1. Read `memberLandingDeps` in `landingdeps.go` and grepped the batch, gather and queue files for notice and beam seams, since my context lacked the member wiring.
2. Read `leadBatch` and the batch member code in `finalize_batch.go` and grepped for `configChangeNotice` callers, since my context lacked who composes member notices.

No throwaway repositories created.
