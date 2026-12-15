```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens for round 1. For each change in the diff, I checked everything that calls, reads or asserts it, covered or not.

**Per change, the set found:**

1. **`gitexec.SkipFreeze` and the `freezeSkipped` check in `gitCommandLine` (`internal/gitexec/freeze.go`).** Covered.
   - Caller: only `runFarm` (`cmd/lym/farm.go:161`), before every farm mode dispatches. The `commands` process is a re-exec through `RunInit` (`internal/farmserve/namespace_linux.go:262`) that passes through `runFarm` again, so it skips too.
   - Docs: the gitexec package doc ("So does every git of a process that called SkipFreeze") is updated. So are the `runFarm` doc, the rule text in `pattern/PATTERN-gitrepo-client-boundary.md:68` and its background bullet at :96-98.
   - The `PATTERN.md` one-liner ("freeze while a `git_check` start runs") is a summary and is not made wrong.
   - The `shuttleengine` doc's `git_check` passage does not describe gitexec's exceptions, so it is not affected.
   - Test seam: `SkipFreezeForTest` in `export_test.go`, used by the new `FreezeSkipped` row.

2. **`gaterun.UntrackedFiles` now returns `(map, error)` instead of `(map, bool)`.** Covered.
   - Callers: `gaterun.RunAttempt` (`attempt.go:88`), `gaterun.StrayLine`, `gatecli.untrackedBeforeRun` through `listUntrackedOrWarn`, and `execution.untrackedFiles` (`farmroute.go:786`).
   - Tests: the `farmroute_integration_linux_test.go:427` seam and `strayfiles_integration_test.go:153`.
   - The seam type `execution.listUntracked` (`run.go:580`) is updated with its doc.
   - The other `UntrackedFiles` hits (gitrepo, fabricengine, weavercli) are `gitrepo.Repo.UntrackedFiles`, a different symbol.

3. **`gaterun.StrayLine` now returns `(string, error)`.** Covered.
   - Callers: `RunAttempt` (`attempt.go:182`) and `runTierChecked` (`tierrun.go:203`).
   - `TestStrayLine` (`internal/gaterun/strayfiles_test.go`) calls `strayFilesLine`, not `StrayLine`, so it is unaffected.
   - `gaterun/doc.go:32` is updated.

4. **New `gaterun.UncheckedLine` and the visible warning on stderr, in the log and in the farm output.** Covered.
   - Callers: `gaterun.warnUnchecked` and `gatecli.warnUnchecked`.
   - Test: the stderr assertion in `TestRunTierStrayFiles/ADirectoryOutsideEveryRepositoryIsNotCheckedAndSaysSo`.
   - Docs: the `runTier` and `runTierChecked` docs, the `RunAttempt` doc and `gaterun/doc.go` are updated.
   - No other doc (`docs/overview.md`, `gatecli/doc.go`, `farmserve`) describes how an unlistable worktree is handled.

5. **`runTier` now warns on a root git cannot list.** Covered.
   - The existing `runTier` tests whose root is no git worktree are switched to `runTierUnlisted`, in `tierrun_test.go` and `tierrun_spawn_test.go`. So their stderr assertions keep holding.
   - The other callers of `e.untrackedFiles` (`budget.go:404`, `run.go:689`, `farmroute.go:757`) keep their signature.

6. **`untrackedBeforeRun` now takes a `testRequest` instead of a root string.** Covered; its only caller is `runTier`.

7. **The stale-start registration moves from gitexec's test into the new kit `internal/testkit/tenterkit`.** Partly covered.
   - Callers: `freeze_linux_test.go` (both tests) and `farmrun_integration_linux_test.go:793`.
   - The kit imports only the standard library, which fits the `internal/testkit/enforcement_test.go` import rules. `testkit/doc.go` keeps no list of kits.
   - The kit repeats the registration file layout as literals (see finding 1).

8. **`farmRig.serverRuntimeDir` (`farmrun_integration_linux_test.go`).** Covered: it is used only by `TestFarmWorktreeFlowsOnOneLiveFarm`. It is wrapped inside the umask shell, and both wrappers exec, so the server keeps the pid that `StartFarm` returns.

9. **Commit messages.** Covered.
   - d1e590f carries a `Root-Cause:` trailer that names the defect the diff removes: the freeze routing in farm processes.
   - The range carries no `Pattern-Departure:` and no `Loosened-Check:` trailer, and none is needed. The removed `stderr.Len() != 0` check is replaced by a stricter one-line warning assertion.
   - This round's directive declares no PATTERN changes.

**Findings:**

1. **LOW, consistency.** Location: `internal/testkit/tenterkit/tenterkit.go:24-40`.
   - Summary: the new shared kit spells tenter's registration layout as literals: `"tenter"`, `"lock"` and a `.json` file name. gitexec keeps the matching names as constants (`registrationDirName`, `registrationSuffix`; `internal/gitexec/freeze.go:49,52`).
   - Why it matters: PATTERN-code-conventions asks that a name that can go stale be one named constant. Now that a second package relies on the kit, a rename in gitexec would leave `TestFarmWorktreeFlowsOnOneLiveFarm` (`farmrun_integration_linux_test.go:793`) registering nothing. That test would then pass without reproducing the freeze condition, and nothing would say so.
   - Evidence: `tenterkit.go:24,28,40`; `freeze.go:49,52`.

No other affected-set members are left wrong.

Tool calls:
1. Read `internal/gaterun/strayfiles_test.go` and grepped `gaterun/export_test.go` and the docs that mention the stray-file check and the freeze verb, to find readers of the changed signatures and wording that my context lacked.
2. Grepped `gatecli`/`farmserve` doc.go and the tenter docs for untracked-listing and freeze wording, to find docs describing the changed behaviour.
3. Grepped the doc.go files and `docs`/`PATTERN.md` for `git_check`, to find every place that states the freeze scope.
4. Read the `shuttleengine` doc's `git_check` passage and the gitexec doc's "Tented starts" section, to check whether either is left wrong.
5. Grepped the tenter packages for registration-name constants, to judge whether the kit's literals duplicate a named production constant.

No throwaway repositories were created.
