```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes cover every member of each set-shaped finding.

Findings left unchecked: none of the set-shaped ones (F1, F4, F8 rerun). F2, F5–F7, F9 and F10 are single-site, so there was no set search to rerun; F3 is the parent's.

All of F1's items (a)–(j) are covered. The rerun found these further members of F1's set (engine behaviour that lost its only test) that neither the review named nor the fix restored:

1. **LOW**: F1/F5 restores, `judgeWrittenPaths` (`internal/fabricengine/bolt.go:102-109`).
   - The `errors.Is(err, gitrepo.ErrPathNotAtRevision)` arm, with HEAD present, has no engine test left.
   - The range removed `never.md` from `TestBolt_CommitWritten`, along with its "neither on disk nor in HEAD" subtest. It also removed `notes/gone.md` and the ghost subtest from `TestBolt_PullThenCommitWritten`.
   - The remaining "missing.md" case runs on an unborn HEAD, which skips the lookup.
   - Deleting that arm would make every never-held path an error and, by inspection, no test would fail. The new corrupt-object subtest covers only the `default` arm.
   - Adding `"notes/gone.md"` back to the "a deleted path is committed beside an added one" write list would cover it. It would not change that subtest's expected changes or `file_written` targets.

2. **LOW**: `TestRestoreDetached` (`internal/fabricengine/detach_integration_test.go`).
   - The range deleted `OnItsBranchLosesAStaleMarker`, the case that showed the engine removes a stale marker when it restores nothing.
   - The core row only chooses that action. The remaining cases restore a checkout or error, so by their names and calls an engine runner that dropped nothing would pass. I did not run that break.

3. **LOW**: `TestClean_UntrackedFileMakesThePairNotClean` (`internal/fabricengine/cleanreason_integration_test.go`).
   - Only code-side dirt is written now.
   - A grep of the engine's tests finds no other `fabricengine.Clean(` call and no assertion of the records-side wording. So nothing shows that `Clean` reads the records worktree's dirt.
   - A core row decides the wording from its inputs, not that the engine supplies the records-side one.

4. **LOW** (weaker): `codetip_integration_test.go`.
   - The range deleted `TestOriginCodeTipReadsAgainOnceARefMoves`.
   - The remaining test pins only that a kept answer is reused. An engine that fed stale ref values to the keep rule would pass it.
   - The review accepted the parallel `HeadContains` deletion as covered by a core row, so the fixer may judge this one the same way.

F4: I found no other loosened assertion that lacks a core row. F8: I found no other delegate introduced by this range. `pairBranchNames` and `slugOfBranch` are in a file the range does not touch, and `classifyRewrite` adapts a repo rather than only forwarding.

Throwaway repositories: none.

Tool calls:
1. `git diff` of ten engine test files, because my context did not show their changes.
2. `git diff` of the health, tree-anchor and clone test files, for the same reason.
3. Grep for one-line `fabriccore` delegates, to rerun F8's search.
4. Greps for remaining coverage of the deleted cases, plus `ScopedPathspec`, `StageAndCommit` and the `TestBolt_CommitWritten` span, none of which my context held.
