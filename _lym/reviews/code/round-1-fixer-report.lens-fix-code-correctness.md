```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fix change set (four commits).

LOW — `internal/tendercli/stopped.go`, `tellParent`: `reason, _, _ := strings.Cut(stop.Reason, "\n")` leaves a dangling "The pane's last lines:" label in the mail for real pane-tail errors.
- Evidence: `withPaneTail` in `internal/shuttleengine/send.go` formats `"%w%s. The pane's last lines:\n%s"`, so the first line ends with `. The pane's last lines:`.
- Run on such an error (unlanded line, `ErrSentTextInDraft`, `ErrForeignBoxText`), the mail reads `…the send did not land. The pane's last lines:; way out: clear the text…`. It announces lines that are not there.
- `TestReviveAndTell_MailsTheOrchAboveTheRun` does not show this, because its fake error (`"%w: the text stayed in the box\npane text"`) lacks the label.
- No pane text leaks and the way out is correct, so this is wording only.

I found nothing else. I traced these by reading, with no runs of my own:
- `RecordsInject` and `revivePending`
- `NotifyAskerHalt`, for a pair, for a beam and for an origin-read failure
- `sendStop`'s three ways out
- `stateWayOut`
- the changed tests against their defects

Tool calls: none. No throwaway repository was created.
