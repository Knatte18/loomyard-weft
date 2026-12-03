```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F1 (resume sites) and F4 (ticks that ask no task) and check the fix covers every member.

Findings left unchecked: none with a set premise that the fixer changed. F2 has no change to cover, and F3 is decision-class.

**no findings**

- **F1:** The non-test setters of `ResumeSessionID` are `samplersession.go`, `crashresume.go`, `relaunch.go`, `accountrelaunch.go`, `prsession.go` and `orchcli/start.go`, plus the testkit recorder. The orch resume goes through `StartSession`, then `start`, `checkResume` and `Prepare`, so it reaches the new `resume` field. The opened-session builder in `command.go` mints a new session id and is not a resume.
- **F4:** The three early returns in `startReady` and the non-scheduling branch of `tick` (catch-up standing, anchor move, adopt hold) all clear the waits. The loop's `break` and `continue` holds fall through to `clearStaleAccountWaits`. Only error returns skip the clear, and those are failed ticks, not holds.
- **Note, outside the finding and not verified:** `resumeConfigDir` with an empty `dirs.Board` still returns the first known directory, while `Prepare` picks through `unboundAccount`. I did not check whether any production engine is built without a board directory.

Tool calls (4):
1. grep for the resume setters and `CarryTranscript`/`CheckResume` callers: my context lacked the full set of resume sites.
2. grep for `AccountWait`, `startReady` and the tick scheduling lines: my context held only slices of `loop.go`.
3. `orchcli/start.go` `resumeOrch` and a grep of `command.go` for resume: my context did not show the orch's launch path.
4. grep of `run.go` for `StartSession`, `start`, `checkResume` and `Prepare`: my context did not show that `StartSession` reaches both.
