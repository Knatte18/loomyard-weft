```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`runnerSessionStarter.StartSession`** (`start.go:205`)
  - Case: `Runner.Start` succeeds, so `RunDir` comes from `run.runDir`, which is `filepath.Join(runDirRoot, runID)`. **Correct.**
  - Case: `Runner.Start` errors. It returns the zero `startedSession` and nothing is saved. **Correct.**
- **`relaunchStrand`** (`start.go:805`)
  - Case: the resume succeeds. `next.RunDir` gets the new launch's directory. Prepare writes the account record into that directory (`claudeengine.go:363`), so the next resume names a directory that holds the account. **Correct.**
  - Case: `fresh=true`. It clears `SessionID` but leaves the old `RunDir`. `launchOrch` skips the resume, and `RunDir` is then overwritten with the fresh launch's directory. **Correct.**
  - Case: `launchOrch` errors. No state is saved, so the recorded `SessionID`/`RunDir` pair stays as it was. **Correct.**
- **`launchOrch`** (`start.go:826`)
  - Case: `SessionID` set and `RunDir=""` (a state file from an older binary). `ResumeRunDir` is empty and the account is picked as before. **Correct.**
  - Case: `ErrNoTranscript`. It falls back to a fresh spec with no `ResumeRunDir`, and the saved `RunDir` is the fresh launch's. **Correct.**
- **`resumeOrch`** (`start.go:861`)
  - Case: the first `StartSession` returns `SessionHeldError`. The spec is reused, so the second attempt still carries `ResumeRunDir`. The first attempt failed in `checkResume`, which runs before the sweep, so no sweep ran in between. **Correct.**
  - Case: the named directory is missing. `resumeConfigDir` → `recordedAccountLaunch` → `ReadJSON` returns `found=false`, nil. With a told worktree it then picks fresh and `writeLaunchedAccount` recreates the directory, because `WriteJSON` calls MkdirAll (`state.go:66`). Prepare reads that record back, so the resume stays consistent with the pick. The result is a fresh pick as before the diff, plus a stub directory with no `run.json` that a later sweep removes. **Correct.**
  - Case: the named directory's `launched-account.json` is unreadable or corrupt. `recordedAccountLaunch` returns an error (`accountenv.go:178-179`). `resumeFailure` wraps it and it is not `ErrNoTranscript`, so `launchOrch` fails the whole orch start. Before the diff the orch named no directory and never read this record. **New failure mode; see F1.**
- **`adoptStrand`** (`start.go:959`)
  - Case: binding a foreign guid clears both fields. The watcher's `recordSessionID` later fills `SessionID` only, so `RunDir` stays empty and the account is picked as before. **Correct.**
- **Watcher `recordSessionID`, and `ResetForFreshLaunch` on the same strand** (`watcher.go:458`, `:941`)
  - Case: `/clear` changes the session id within the same launch. `RunDir` is unchanged and still names that launch's account. **Correct.**
- **`Runner.start`** (`run.go:676`)
  - Case: an interrupted-predecessor resume replaces the spec. The sweep receives `resume.spec.ResumeRunDir`, which is `pred.runDir`, so the predecessor directory is kept for the later `setAside`. **Correct.**
  - Case: a fresh spec with `ResumeRunDir=""` sweeps exactly as before. **Correct.**
  - Case: start retries. The sweep runs once, before the retry loop, and a retry never re-sweeps. **Correct.**
- **`sweepOrphansOpportunistic`**
  - Case: keep is passed through; the early-return paths are unchanged. **Correct.**
- **`sweepOrphans`** (`rundir.go:413`)
  - Case: `keep=""`. `filepath.Join` never yields `""`, so nothing is spared. **Correct.**
  - Case: keep equals `root/&lt;id&gt;`. This holds when the resuming Runner has the same `cfg.RunDir` and `anchorPath` as the launch that recorded it, because both sides build the path with `filepath.Join(runDirRoot(cfg, anchorPath), id)`. **Correct.**
  - Case: keep differs only in form, such as a trailing slash or a symlinked anchor. The comparison misses and the directory is swept. The recorded path always comes from the same join, so this is not reachable from the orch path. **Correct.**
- **`TestRunner_Start_SweepKeepsTheResumedRunDir`**
  - Case: the seeded `RunState` has no `SessionID` and no outcome, so without the fix the sweep would remove the resumed directory. The test would fail on a revert. **Correct.**

**Findings**

- **F1 — LOW, design** — `internal/orchcli/start.go:861` (`resumeOrch`)
  - Summary: naming `RunDir` makes an unreadable or corrupt account record in the old run directory fail the whole orch start. Before the diff the same resume picked an account afresh.
  - Evidence:
    - `internal/shuttleengine/claudeengine/accountenv.go:177-179`: `recordedAccountLaunch` returns the read error.
    - `internal/shuttleengine/claudeengine/resume.go:49-51`: `resumeConfigDir` propagates it.
    - `internal/orchcli/start.go:829-831`: `launchOrch` falls back only on `ErrNoTranscript`.
  - The record is written atomically, so this is a rare path. The refusal names the directory but gives no way forward.

Out of my lens, in one sentence: the diff spares the directory only in the resuming start's own sweep, so other starts' sweeps can still remove it in the meantime, for example after `lym orch stop` leaves the run reading `running` with its strand gone (`rundir.go`, the `runOutcomeStopped` keep rule).

Tool calls:
1. `grep` for `writeLaunchedAccount` and a read of `claudeengine.go:225-236`, to confirm Prepare records the account in the new run directory. My context had the account read path but not its writer.

No throwaway repositories were created.
