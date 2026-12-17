```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, list what reads, asserts or describes it, and flag anything the diff leaves wrong.

**Affected set per change**

1. **`checkTenterStart` now refuses a hub start that has no approved host git policy (`internal/shuttleengine/tenter.go:740`).**
   - Callers: `checkSessionStart`, which is reached from `launchWithTenter` (`prepareLaunch`, `open.go:218`, `relaunch.go:72`), `TentingChanged` and `tenterAcceptsRestart`. All are covered, and a refused restart still leaves the session running with one notice.
   - Tests:
     - `TestRunner_StartsSessionsInTenter` is covered: new rows were added and the fake check dispatches on `ConfigDir`.
     - `TestRunner_TentingChanged` is covered by fix commit 465dc48, which adds a linked worktree and a policy.
     - `accountlinks_linux_test.go:128-132` records `guarded` from every check call. It runs under `tentingCfg`, which has no Bolt checkout, so `checkHostGit` is skipped and the test is unaffected.
   - Docs:
     - The `checkTenterStart` doc (`tenter.go:724`), the file header (`tenter.go:6`), package doc `doc.go:78-81`, `docs/overview.md:859` and `pattern/PATTERN-tent-git-writes.md:132-140` are all covered.
     - The `launchWithTenter` doc (`tenter.go:643-668`) is not covered. It lists each refusal of a launch and does not include the new one; see F1.

2. **`reviveLine` now refuses a revival in a hub that has no approved host git policy (`tenter.go:569`).**
   - Callers: `reviveRecordingTented`, then `revivalWrapUnder`, then `RevivalWrap` and `RevivalWrapRequiringTenter` (`loomcli/brokerrun.go:423`, `battencli/wire.go:1386`, `reedcli/cli.go:148`). The error path is unchanged and nothing is replayed.
   - Tests:
     - `TestRevivalLine` is covered, with a new row and a linked checkout for the pane directory.
     - `tentcredentials_test.go:115` and `tenterreach_test.go:222` call it with an empty `BoltDir`, so the check is skipped and the tests are unaffected.
   - Docs: the `RevivalWrap` doc (`tenter.go:331`) is not covered. It names only "a config that does not load, or a start tenter refuses" as the errors that replay nothing. A missing policy is not `tenting.ErrRefused`, so it falls outside that list; see F1. `doc.go:170` repeats the same list but stands beside the new package-doc lines at 78-81.

3. **New `fabricengine.CheckHostGit` and `HostGitCheck`, and `openHostGitAt` now goes through `openHostGitUnder`.**
   - Callers: `OpenHostGit`, `OpenHostRecords` (`hostrecords.go:22`) and the shuttleengine `checkHostGit`. Their behaviour is unchanged.
   - Docs and tests: `fabricengine/doc.go:83` and `broadhostgit_linux_test.go` are covered.
   - Rules: `PATTERN-fabric-boundary` is kept, since no git runs outside fabricengine. The `PATTERN-lym-files` stage directory is still made through `makeStageDir` under the host state directory. Both are covered.

4. **Pattern background `PATTERN-tent-git-writes.md`.**
   - The one-line summary in `PATTERN.md:34` is unchanged and still true, and the directive declares no PATTERN changes. Covered.
   - Its "Held by" list names the shuttleengine tests but not `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy`, which now also holds `CheckHostGit`. That is an omission, not a false statement, so it is not filed.

5. **Research study preamble and its README entry.**
   - Both are updated together, as `PATTERN-research-preamble` requires. Covered.

6. **Commit messages.**
   - d7e458a carries `Root-Cause:` naming the defect the diff removes: the start checks read only the agent policy.
   - 465dc48 needs no trailer. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and no loosening needed one.

**Findings**

- **F1.** Severity LOW, class consistency, location `internal/shuttleengine/tenter.go:331`, where the `RevivalWrap` doc lists the errors that replay nothing.
  - The doc says only "A config that does not load, or a start tenter refuses, is an error with the way forward, and nothing is replayed." A revival in a hub whose host git policy is missing is now also refused (`tenter.go:569`). `tenting.ForHostGit` returns that refusal without `ErrRefused` (`internal/tenting/hostgit.go:87-89`), so it is not "a start tenter refuses".
  - The `launchWithTenter` doc (`tenter.go:643-668`) has the same gap: it lists each launch refusal and does not include the host git one.
  - Fix: add the host git policy refusal to both contract lists, or reword each list so it covers the refusal.

Tool calls:
1. Searched for tests that use tenter fixtures and for prose naming the host git policy, to find readers outside the manifest.
2. Searched `PATTERN.md` and stencils for the `tent-git-writes` entry and for approve wording, to check the rule documents.
3. Read `withTenterCheck` in `fixture_test.go`, the sibling fake checks and `doc.go:60-90`, to see whether other tests record check paths in a hub.
4. Read the `accountlinks_linux_test.go` fake check and fixture config, to see whether the second check call overwrites the recorded guarded paths.
5. Read the `RevivalWrap` doc (`tenter.go:305-348`) and `doc.go:160-185`, to compare the exported revival contract with the new refusal.

I created no throwaway repositories.
