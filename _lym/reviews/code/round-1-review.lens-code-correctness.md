```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the functions and branches the diff changes.

## List: branch, case run, result

**`internal/shuttleengine/run.go`, `launch`**
- `holdStart` fails: the run dir is removed and there is no strand. Correct.
- `AddStrand` or `saveRunState` fails: the run dir is removed and the deferred `Release` runs on the open fd. Correct.
- `awaitStartup` or `loadSkillsThenPrompt` fails: `finalize` makes the record terminal and the strand is removed. Correct when both steps complete. See finding 1 for a removal that fails.
- `PromptLine == ""`: the record reads pending although the launch line already carries the task. **Wrong, finding 2.**
- Killed after the prompt is typed but before the mark is cleared: the record reads pending although the task was sent. **Wrong, finding 2.**
- Killed in a start-path account relaunch: the outcome is still running, the mark is still set and the strand is held, so it is listed and removable. Correct.

**`recordStartFinished`**
- Success on a record a stop already made terminal: only the mark changes and the outcome is kept. Correct.
- The write fails: the run is torn down, but the start may launch again. **Finding 3.**

**`holdStart`**
- Fresh directory: the lock is taken before any record exists, so no probe contends for it. Correct.

**`readCutOffStart`**
- Absent or corrupt record, terminal outcome, or no mark: not cut off. Correct.
- Lock held: not cut off. Correct.
- The start finishes between the first read and the probe: the second read under the lock settles it. Correct.
- The lock probe errors: the error is returned. See finding 4.

**`Runner.CutOffStarts`**
- Root absent, empty `roles`, or nothing cut: returns nil. Correct.
- `ErrNoSession`: returns nil. Any other status error is returned. Correct.
- Strand untracked or not removable: dropped. Correct.
- Strand live but the record already reads `stopped` from a failed stop: dropped. **Wrong, finding 1.**

**`attach.go`, `reconstruct`**
- Record present or absent: the pid is set and the mark is cleared. Correct.
- The write fails: logged, and the mark stays. No listed role is attached, so this is harmless.

**`internal/dobbyengine/cutoffstart.go`, `cutOffStartStep`**
- Nil shuttle, nil `Notice` or not a probe tick: no-op. Correct.
- `Notice` fails: the session is kept, the error is returned and the next probe tick retries. Correct.
- Two cut starts and the first post fails: the second is still handled. Correct.
- `StopStrand` fails after the line went out: the retry never happens. **Finding 1.**
- Nil `cutOffPosted` map: created before the write. Correct.

**`cutOffStartLine`**
- Empty `StrandName`: falls back to the GUID. Correct.
- Role intake: names the start verb. Correct.
- Role piecer: says the session has no task. **Wrong, finding 2.**

**Other changes**
- `runnerAgentShuttle.CutOffStarts` with a runner build error: the error is returned. Correct.
- `sendStartPrompt`, `noticeStartPromptHeld`, `postRefusedReexec`: moved with the same behaviour. Correct.
- The new test's `Goexit` start: the lock is freed by the defer, `recordStartFinished` is not deferred and never runs, and the channel orders the shared reads. Correct.

## Findings

**1. MEDIUM, design. `internal/dobbyengine/cutoffstart.go:67` with `internal/shuttleengine/cutoffstart.go:100`**

A stop that fails to remove the strand is never retried, so the idle session stays up after the orch was told that lym ends it.
- `StopStrand` calls `stopRecorded` (`internal/shuttleengine/stop.go`), which first writes `Outcome = stopped` and then calls `removeStrandIfPresent`.
- If `reed.Status` or `RemoveStrand` fails there, the step returns an error and keeps `cutOffPosted`, meaning to retry.
- On the next probe tick `readCutOffStart` requires `rs.Outcome == runOutcomeRunning`. The record reads `stopped`, so the run is no longer listed.
- The step then reports success, and the failure episode recovers. The session stands live and idle for good, which is the state the board entry rules out.
- The same filter hides a start killed inside `abandonStartup` between `finalize` and `removeStartupStrand`, which retries for seconds.
- Fix: list a pending record with a free lock whose strand still stands whatever its outcome, or have the step retry each posted GUID until its strand is gone. The existing cut-off test can cover it by setting `h.reed.RemoveErr` for one step.

**2. MEDIUM, design. `internal/shuttleengine/run.go:740` and `internal/dobbyengine/cutoffstart.go:81`**

The mark also covers sessions that already have their task, and the posted line then states something false.
- With no skills, claude's launch line carries the prompt pointer and `PromptLine` is empty (`internal/shuttleengine/claudeengine/claudeengine.go:380-384`).
- The shipped role table gives `piecer: []` (`internal/agentconfig/*.yaml`, line 27), and the piecer is in `cutOffStartRoles`. So a piecer whose start is killed during `awaitStartup` is already at work on its stop.
- For the other roles, the same holds for a kill between the submitted prompt line and `recordStartFinished`, a window that includes the send's verification.
- The dobby then ends a working agent and posts "its session has no task". The orch is not told that the agent may already have acted, such as an intake agent that filed notes.
- `RunState.StartPending`'s doc comment, "until the start has given the session its task", is wrong for the same case.
- Ending the agent is defensible, since no record names it. Fix: make the line true, for example by reading `PromptTaken` and the empty `PromptLine`, or by saying the start was cut off before lym recorded it and the agent may have begun. Correct the field's comment too.

**3. LOW, design. `internal/shuttleengine/cutoffstart.go:32-39`**

A failed clear of the mark can launch a second agent after the first already took its prompt.
- `recordStartFinished` returns `abandonStartup(OutcomeDied, …)`. `startRetryable` (`internal/shuttleengine/startupsetup.go:65-67`) is true for `OutcomeDied` with the strand removed.
- `start` therefore launches again and logs "start failed before the provider took its first input", though the prompt had been delivered. The first agent may have acted in between.
- Fix: return an outcome or flag that `startRetryable` rejects.

**4. LOW, design. `internal/shuttleengine/cutoffstart.go:71-74`**

One run directory whose lock probe fails hides every other cut-off start.
- `CutOffStarts` returns `nil, err` on the first `readCutOffStart` error. A start lock that cannot be opened in one directory, such as from bad permissions, then blocks the whole step on every probe tick.
- An unreadable record is skipped instead, so the two cases are handled differently.
- Fix: collect the errors, go on, and return the listed starts beside the joined error. The step must then act on both.

## Tool calls

1. `startRetryable` and `finalize`: my context lacked whether a failed clear is retried and what the teardown writes.
2. `Relay.Hand` and `dispatch`: my context lacked whether `Notice` can report success with nothing sent. For this kind of line it returns an error when no orch is recorded.
3. The triage start's callers and `autonomyengine/handover.go`: needed to check the way-forward wording for the triage role. A killed start verb gives `OutcomeNotSent`, so the line is due again and the wording holds for module starts.
4. The claude launch line and the shipped role skills: needed to see which listed roles launch with an empty `PromptLine`.

I created no throwaway repository.
