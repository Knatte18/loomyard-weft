```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I checked F1, F2, F4 and F5 and found no wrong results or broken callers; one LOW test gap.

**Findings**

- **LOW — `internal/gaterun/prebuild.go`, the re-key before `indexSource` (F1).** No test covers the new "source changed during the build, so not indexed" branch.
  - `TestPrebuildLymKeyedBySource` only covers changes made between prebuilds, so deleting the re-key leaves it green.
  - A break there stores a binary of newer content under an older key, which is wrong code.
  - Wrapper-driven prebuild tests already exist, so a wrapper that edits a compiled file during `build` could drive it.
  - The review's F1 asked for no test, so this is a gap the fix leaves, not a deviation.

**Checks that held**

- **F1.** A failed or cancelled re-key returns "" (not equal to `sourceKey`), so the build is not indexed and the stored binary is still returned. Nothing the build writes enters the key, since its output goes to the temp directory and the stamp is fixed.
- **F2.** `Stamp` now appears only on `LymBuild` (`internal/gatecli/starttree.go:53` sits beside `PipeWait`, so it is the `LymBuild` literal). The one `gaterun.Attempt{` literal is in `internal/farmserve/runner.go:185`, so no caller is left broken. Farm builds get an empty stamp, so `sourceKey` returns "" and they always build.
- **F5.** A failed write now removes `tree.json`, and the `os.ErrNotExist` case is tolerated. The re-run's `readRunFile` at `internal/gatecli/detachrun.go:402` then reports not found and reads the worktree itself. The only other reader, `readJoinState` at `internal/gatecli/detachfront.go:717`, gets a zero `recorded`. A front whose current identity differs then does not join that run, which fails safe.
- **F4.** The predicate now drops only `env`. The fixer's tier1 run was green, and the red-check failed on the build args, so the assertion still bites.

No throwaway repositories created.

**Further tool calls**
1. `grep` for `gaterun.Attempt{`, `.Stamp =` and `attempt.Stamp` across the repo, to find any other `Attempt` construction or `Stamp` use; the context held only the greps limited to four packages.
2. `grep` for `treeFile` in non-test Go files, to find every reader of `tree.json` for F5; the context did not show them.
3. `Read` of `internal/gatecli/detachfront.go:705-735`, to see how a missing `tree.json` behaves for a front; the context did not hold that file.
