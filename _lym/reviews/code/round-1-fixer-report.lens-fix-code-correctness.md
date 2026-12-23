```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**1. MEDIUM: the F2 test passes with the F2 defect back in place**
- Changed text: the new block in `TestCommitRecordsVerb` (`internal/loomcli/commitrecords_test.go`), and the line `recordParkHandBack(c.location, c.runID, time.Now())` in `commitRecordsCmd`.
- The test calls `recordParkHandBack` directly. Delete the call from `commitRecordsCmd` and the test still passes, although a park then records no hand-back.
- The red-check only broke the helper's `Action`, not the wiring.
- `TestPRContinueCmd_RefusesTheStrandItsEnvironmentNames` shows that a command can be run through `clihelp.Execute` here. I have not checked whether `--park`'s merge probe over a temp directory is allowed in tier 0.

**2. LOW: batten's hold no longer ends on a handed-back attempt's hand-on time**
- Changed text: `newestOpenAttempt` in `internal/arbiterstop/holdreading.go`.
- Take an arbiter hand-on at key K. The Go driver appends the hand-back record, then sends notices, writes the report and parks. A poll in that window used to get `HandOnAt` and release. It now reads no attempt, and `StopHold` (`internal/battenshed/stophold.go:67-86`) holds until the park marker appears.
- If that attempt used the last spawn, `!SpawnsLeft && !Attempt` ends the hold at `since` instead of at the hand-on time. `notice.go:358` then measures `noticeReportWait` from the older time.
- If the park fails, the hold now runs to the timeout backstop.
- After the hand-back record is written, `StopHold`'s documented rule "an attempt's hand-on at or after since ends it at that time" no longer applies. The window is short on the normal path.

**3. LOW: an unreadable attempt record now steps without any log line**
- Changed text: `resumeOpenAttempt` in `internal/sheddriver/drive.go`, `if envelopePath == "" { return Stop{}, false, nil }`.
- Take an open attempt directory whose `ReadTacklerAttempt` or `AttemptEnvelope` call fails, with a corrupt record for example. Before, `os.ReadFile("")` failed and logged "the open attempt's stop envelope is unreadable; stepping instead". Now the driver steps beside the attempt silently, and both read errors are dropped.
- The review's fix asked for silence only "When no attempt was open", which is not this case.

The other changed paths hold: the per-attempt spawn-time check in `resumeOpenAttempt`, the new `AttemptEnvelope` signature and its callers, the `Cause` fallback in `reportFor`, and the F5 and F6 tests.

Tool calls (3 of 6):
- grep of `internal/battenshed` for the hold reading's fields: the consumer of `HoldReading` was not in context.
- Read of `internal/battenshed/stophold.go`: needed to run the changed reading through `StopHold`.
- grep for the `StopHold` and `HoldReading` callers: needed to see how the returned end time is used.

I created no throwaway repositories.
