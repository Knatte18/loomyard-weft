```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F2 and F3 change set.

**Sets left unchecked:** none for F2 and F3. F1 changed no files, so I ran no search for it.

**Findings**

1. **LOW**: `internal/boardengine/ownerset_integration_test.go`, `buildOwnerFixture` (F3). A comment no longer sits on the code it explains.
   - "git escapes a backslash in a config value, so only a forward-slash URL is one a copy can repoint." is still directly above `bare := newBareRemote(t, side)`, which now keeps the native path.
   - The `filepath.ToSlash` calls it explains moved to the `newBoardRepo` line, below a second comment, and to the `git clone` line.

2. **LOW**: F2's set, under PATTERN-test-isolation's "A test that installs a process-global seam takes its copies before installing it". Two sites in the same package still install before they copy:
   - `internal/boardengine/boltreplay_integration_test.go:93-95`: `newReplayedHub` calls `boardkit.InstallReplay(t)` and `registerHeddleReplay()`, then `hubforge.CopyHub`.
   - `internal/boardengine/endedset_integration_test.go:40-41`: `boardkit.InstallReplay(t)`, then `hubforge.CopyHub`.
   - Neither order comes from this branch: `endedset_integration_test.go` is not in the branch diff, and the diff of `boltreplay_integration_test.go` shows no change to lines 93-95. Both copy a plain shape, not a registered template that adds pairs.
   - The other copy sites in the grep of `internal/boardengine` copy first and install after.

For F3, `"side"`, `"other"` and `"remote.git"` are each written once on the owner-fixture side. `"hub"` also appears in `RecordsBranchName("hub")`, which the fix did not touch and no copied path depends on.

Throwaway repositories created: none.

**Tool calls**
- Grep of install and copy sites in `internal/boardengine`: my context did not show the sibling test files.
- Grep of the path literals and template and `seedHead` uses: my context did not show the other users of `ownerFixture`.
- Branch diff stat, function and install lines of the two sibling files, and their diff: my context held neither file.
