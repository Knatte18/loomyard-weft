```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, under the code-scope lens.

**Decisions.** The decision record alone is the answer key. It has no `Added after Discussion` entries.
- **G1:** Check which launch updates `State.LaunchedAt`. If a lost restart line can drop a role change, keep the reread owed in the orch's state until a session has been handed it.
- **G2:** Check the phase list against the clear cycle's steps.

**Per change:**
- **C1, state fields and helpers:** `State.RoleRereadOwed`, `State.RoleRereadOnLaunch`, `oweRoleReread`, `settleRoleReread`, `settleLaunchReread`, and `ResetForFreshLaunch` keeping Owed while clearing OnLaunch (`internal/orchengine/state.go:168-176, 500-507, 539-557`). Traces to G1.
- **C2, restart pointer:** `RenderRestartPromptFor` names the role while a reread is owed and returns `reread` (`internal/orchengine/prompt.go:272-286`). Traces to G1.
- **C3, launch plumbing:** `launchOrch` and `resumeOrch` report `namesRole`/`reread`, and `relaunchStrand` records both fields (`internal/orchcli/start.go:866, 883, 903-952`). Traces to G1, since every launch moves `LaunchedAt` and so needs the owed state.
- **C4, settling the reread:** an idle turn end after the launch (`watcher.go:363`), hook delivery (`watcher.go:1321`) and the reload pointer's turn end (`watcher.go:1426`) each settle it. Traces to G1, the "until a session has been handed it" half.
- **C5, owing the reread at a clear or compaction:** `oweRoleReread` in `tickClearing` (`watcher.go:1216`), `startAutoReload` (`watcher.go:1250`) and `reloadAfterCompaction` (`watcher_compact.go:46`). Traces to G2: it covers the phase list's edges (pointer timeout, withdrawn step, render failure) where the session returns to idle without reading the role. It also feeds G1.
- **C6, `doc.go` restart paragraph** (`internal/orchengine/doc.go:35-38`): forced by C1 and C2, whose behaviour it describes.
- **C7, tests:**
  - forced by C1–C5:
    - the new row in `TestStart_ResumesTheRecordedSession` and its assertion on both fields;
    - `TestWatcher_LaunchRereadSettlesOnlyWhenTheLaunchedSessionAnswers`;
    - the Owed assertions added to the clear-cycle, resume-timeout and compaction render-failure tests.
- **C8, file-length work:** `soleOrchStrand` moves to `status.go`, `storeReading` moves to `state.go`, and the ratchet entries drop to 1041 and 1458 (`cmd/lym/filelength_test.go:9-12`). Forced by C3 and C4, which add lines to `start.go` and `watcher.go`. PATTERN-file-length lets a listed file only shrink, and the counts match `wc -l`.

**Per decision:**
- **G1:** built by C1, C2, C3 and C4, with C5 feeding it.
  - **Launch half:** every launch that writes `LaunchedAt` sets the owed flag through `relaunchStrand`. An adopt goes through `ResetForFreshLaunch` and keeps the flag. The summary answers the config-driven role change through `RenderRoleFile` running before each launch.
- **G2:** built by C5. The diff leaves the phase list unchanged: `handoff-requested` stays excluded, and `clearing`, `resuming` and `compacting` stay in as a backstop. It closes the edges with the owed flag, and the summary's "The phase list" section states that verdict. The diff's answer to the check is that conclusion plus C5, so G2 is built.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built.

Tool calls: none. Inherited context held everything this lens needed. No throwaway repositories created.
