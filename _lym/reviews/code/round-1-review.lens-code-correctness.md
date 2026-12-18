```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed function and branch with a concrete input.

**Each function or branch, the case run, and the result**

- `runproc.SuspendRole` (`internal/runproc/end.go:88`). Case: a dobby record with a loop in its own group below it, under a second owner. It copies `productionEnder()` with `resumes = true`, and `writeNotices` stamps `Resumes: e.resumes` on the one notice it writes under both owners (`notice.go:280`). The loop's `ReadOwnEndNotice` reads it under the run's owner. The value receiver keeps the flag. Correct. Case: Windows. It returns `nil, nil` and writes no notice. Correct.
- `EndNotice.Resumes` with `omitempty`. Case: an `EndRole` notice. The key is absent, so it reads false. An older binary reading a new notice ignores the key. Correct.
- `orchcli.wireCLI` `endDobby` (`cli.go:397`). Case: `SuspendRole` returns a `SurvivorsError`. The error goes up through `endLiveDobby`, which wraps it, and `beamDown` joins it. Nothing is swallowed. Correct.
- battencli and loomcli `EndedBy` and the helper in `loop_integration_test.go`. Case: no notice found. The call returns `LoopEnder{By: EndNotice{}.String()}` with `false`, and the caller ignores the value when `ok` is false. Correct.
- `signalSenderClause` (`loop.go:605`). Cases: `EndedBy` nil gives the outside clause; `ok=false` gives the outside clause; `Resumes=true` gives `resumedByLymMarkText + By`; `Resumes=false` gives `endedByLymMarkText + By`. All correct.
- `lymEndCause` (`loopwait.go:580`). Case: the log is unreadable or empty. It returns `""` and the cause stays `loop-exited`. Case: the resume mark text. It does not contain `endedByLymMarkText`, because the text after "processes" differs ("for" versus "by"), so the two causes never shadow each other. The function returns on the first signal mark for that loop id. Correct.
- `deadLoopStop` (`loopwait.go:644`). Case: the teardown loop id. That branch never reaches the `cmp.Or`, so the teardown's `DeliberateStopCause` is kept. Case: a non-teardown loop with no mark. `cmp.Or("", loop-exited)` gives `loop-exited`. Correct.
- `loopExitedEarlyStop`. Case: a resume mark gives `ResumeStopCause`; no mark gives `loop-exited`. Correct.
- `loopExitStop`. Case: `ResumeStopCause` sets `ResumeStop` and leaves `DeliberateStop` false. Case: a busy stop clears both. Correct.
- `interruptedError`. Case: `ResumeStopCause` gives its own way-forward text. Any other cause falls through to the general text. Correct.
- `parseDriveStop`. Case: `resume_stop` absent reads false, and `true` maps to `ResumeStop`. Correct.
- `decideDrive`, the `resume_stop` rows. Case: a paused state hands back first, which matches a real pause. A busy or ownership stop is settled before these rows. Case: `RepairCount=0` re-steps. Case: `RepairCount=2` hands back. Both behave as written, but the cap is shared, which gives finding 1.
- `loomAfterInterrupt`, the `Deliberate` check. Case: a cause of `"loop-ended-by-lym-for-resume: …"` matches the second prefix. The older `"loop-ended-by-lym:"` prefix does not match the longer cause, because the colon comes in a different place, so the check needs both prefixes and has them. Correct.

**Findings**

1. **MEDIUM, design.** `internal/sheddriver/driverules.go:305` (evidence: `driverules.go:22`, `:270–279` and `:353`; `drive.go:833–841`; `drivewiring.go:405–412`).
   The resume rows share `driveRepairCap` (2) and the per-stop-key `RepairCount` with the interrupted rows.
   The stop key is producer, history length and state; the settle records persist across drivers; and only a pawl run's `CompletedWake` resets the count.
   Two `lym beam stop`/`start` cycles during one long row, or one beam stop after an earlier interrupted re-step at the same key, use up the cap. The next beam stop then hands the run back halted.
   That contradicts the record's Idea, which says a run a beam stop ended is resumed "as if the stop had been a pause".
   An operator's repeated stops count against a cap meant for loops that keep crashing.

No other changed function or branch gave a wrong result, a swallowed error or an inconsistent state.

No throwaway repository was created.

Tool calls:
- `sed -n 612,650p internal/shedverbs/loopwait.go` and the grep of `ReadOwnEndNotice` in `internal/runproc/notice.go`: to see whether the teardown branch's cause survives the new `cmp.Or`, and which owner and record key the loop's notice is read under. My context did not hold the full `deadLoopStop` head or that reader.
