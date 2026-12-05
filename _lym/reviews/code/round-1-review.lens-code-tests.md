```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke.

**Per critical behaviour: the test that pins it, or none**

1. **A restart pointer names the role while `RoleRereadOwed` is set** (`RenderRestartPromptFor`). Pinned by the new row "a recorded id whose last restart pointer went unread…" in `TestStart_ResumesTheRecordedSession` (`internal/orchcli/start_test.go:1567-1573`).
2. **A launch whose pointer names the role saves both fields set; one whose pointer does not saves both clear** (`relaunchStrand` / `launchOrch` / `resumeOrch`). Pinned by the assertion added to every row of `TestStart_ResumesTheRecordedSession` (`start_test.go:1743`). It covers resume, fresh and last-handoff sources.
3. **A typed `/clear` sets the owed flag and the pointer's turn end clears it** (`tickClearing`, `tickResuming`). Pinned by `TestWatcher_HandoffCompleteClearsThenResumes` (`internal/orchengine/watcher_test.go:708,723`).
4. **A reload whose pointer times out keeps the flag set.** Pinned by `TestWatcher_ResumeTurnNeverEndingReturnsIdleUnknown` (`watcher_test.go:840`).
5. **An automatic compaction sets the flag before the role render.** Pinned by `TestWatcher_AutoCompactionReloadGoesIdleWhenTheRoleRenderFails` (`watcher_test.go:1773`).
6. **A launch's reread settles only at an unlimited turn end after `LaunchedAt`, and never settles a reread a cycle owes** (`settleLaunchReread` in `tick`). Pinned by `TestWatcher_LaunchRereadSettlesOnlyWhenTheLaunchedSessionAnswers` (`watcher_test.go:848-883`). It is one table test with no overlap; no existing test asserts these fields.
7. **`ResetForFreshLaunch` keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`.** This is the adopt/bind path (`adoptStrand`, `start.go:1038`) and the watcher's `resetForOtherStrand` (`watcher.go:861`). **No test pins it.** `TestResetForFreshLaunch` (`internal/orchengine/state_test.go:287-347`) seeds and asserts neither field. `TestStart_ResumesTheRecordedSession` cannot catch a break, because `relaunchStrand` overwrites both fields after the reset (`start.go:883`).
8. **A completed `/compact` cycle sets the flag** (`reloadAfterCompaction`, `watcher_compact.go:46`). **No test pins it.** No test in `internal/orchengine` asserts `RoleRereadOwed` on the compact-cycle path. A grep of `*_test.go` for `RoleRereadOwed` hits only `watcher_test.go:708,723,840,872,879,1773` and `start_test.go`.
9. **A pointer the session-start hook delivered clears the flag** (`typeReloadStep`). No test, and none needed: if this broke, the flag would stay set and the next restart would ask for one spurious reread. Nothing is lost or corrupted, so this is no finding.

No narrow tests were added that one broad test could hold. No tautological test was found.

**Findings**

- **MEDIUM — design.** `internal/orchengine/state_test.go:287` (`TestResetForFreshLaunch`). Nothing pins that `ResetForFreshLaunch` keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`. If the reset dropped `RoleRereadOwed` on an adopt or bind, a role reread would be lost — the defect this task fixes — and no test would fail.
  - Evidence: `state.go:500-507` (the behaviour), `state_test.go:292-345` (neither subtest seeds or asserts the fields), `start.go:883` (`relaunchStrand` overwrites the fields after the reset).
  - Fix: in the existing `idle` subtest, seed `RoleRereadOwed: true, RoleRereadOnLaunch: true` and assert the first stays true and the second becomes false.
- **LOW — design.** `internal/orchengine/watcher_compact.go:46` (`reloadAfterCompaction`). No test asserts that a completed `/compact` cycle sets `RoleRereadOwed`. Removing that call would leave a compact-cycle reload that later times out or is withdrawn returning to idle with nothing owed, and no test would fail.
  - Evidence: the grep of `RoleRereadOwed` across `*_test.go` (no hit in `watcher_compact_test.go`); `watcher_compact_test.go:512` `TestCompact_CycleReloadsPluginsThenPointerNamingTheNote` is the existing broad test.
  - Fix: add the assertion to that test while its phase is resuming.

**Tool calls**
1. A grep of `*_test.go` for `RoleRereadOwed`/`RoleRereadOnLaunch` and for the names of the relevant tests, to find which tests assert the new fields. The manifest held only the diff's test hunks.
2. A read of `internal/orchengine/state_test.go:287-347` (`TestResetForFreshLaunch`), to see whether it compares whole structs or named fields. The manifest did not include this test.
3. A read of `internal/orchengine/watcher_test.go:1589-1698` (the hook-delivery test), to see whether it asserts the flag on the hook-delivery path. The manifest did not include this test.

I created no throwaway repositories.
