```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round's change set.

Findings whose set I left unchecked: none.

1. **LOW** · `internal/fabricengine/destroy.go`, the `DropLocal` loop with `keepTipMovedOff` (`originreconcilemoves.go`)
   - **Summary:** on the late-commit path, `commits_dropped` omits the commit the reset moved off.
   - **Evidence:** the entry is appended with `strings.Join(plan.localOnly, " ")` before `keepTipMovedOff` reads `previous`, and the helper appends only `tag_created`. A caller reading the record sees fewer dropped commits than left the branch.

2. **LOW** · `internal/fabricengine/originreconcilemoves.go:3`, the file header
   - **Summary:** the header no longer covers what the fix put in the file.
   - **Evidence:** it says "It also holds the reads a local drop judges a branch by before it moves the branch to origin's tip." The file now also holds `keepTipMovedOff`, which runs after the move and creates a tag.

3. **LOW** · `internal/fabricengine/originreconcilemoves.go:171-172` (`dropLocalBeforeTipReadHook`) and `export_test.go:137`
   - **Summary:** both comments describe one read made to move the branch, but the hook now also runs on an earlier read.
   - **Evidence:** `DropLocal` calls `requireTipStands` twice per plan, the first time before the untracked-file removals. `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip` now refuses at that first call.

4. **LOW** · `internal/fabriccli/anchor_integration_test.go`, the doc comment of `TestCommand_Anchor`
   - **Summary:** the file header gained the killed-move resume, but the function's doc and the subtest group name did not.
   - **Evidence:** the doc still says "On one, pairs move and a child forks across its parent's move." That hub's group now also runs the killed-move subtest.

Calls made (no throwaway repositories created):
- grep for the old test name, `restoreReplayTip` and wording of the old move rule: sibling files were not in my context.
- grep for comments and docs describing the local drop: only parts of those files were in my context.
- grep of the `gitrepo` and `fabricengine` package docs for affected statements: neither `doc.go` was in my context.
- grep for study references, plus the branch's commit list: needed to check that the F1 set is complete.
