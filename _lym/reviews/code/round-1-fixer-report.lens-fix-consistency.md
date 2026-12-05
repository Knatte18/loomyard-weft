```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: I checked the change set against the surrounding text and twin code. No findings.

- **Docs and comments:** Every place that says the seven-day forecast refuses no session now carries the "horizon" qualifier or the known-time exception, and all of them agree: `forecast.go` (`fitRefusal` and `refusal` doc comments), `doc.go:140`, the reference doc's Admission section and the change description.
- **Skip rule:** The new skip rule is stated in `fitRefusal`'s doc comment, the package doc, the reference doc and the change description. `pickorder.go:185` is the only other caller of `fitRefusal`, so `fitOrder` picks the rule up without a change.
- **First launch:** The `holdsPending` shortcut is gone for a known time (`launchroom.go:95`). The `ReserveLaunchRoom` doc, the package doc, the reference doc and the change description all say the first launch is judged afresh.
- **Session history:** The remove-and-restart behaviour in `AppendSessionSpan` does not contradict `ExpectedSessionTime`'s doc, which still says an undecodable history is an error naming it. The existing `AHistoryThatDoesNotDecodeIsNamed` row still holds, since only the append path repairs the file.

Minor: the `forecast.go` file header still says a known time "needs room in each window to the end of that time", without the skip exception. It is a one-line summary and not wrong, so I did not raise it.

Tool calls:
1. `grep -rn "fitRefusal\|holdsPending\|unjudged\|does not wait\|refuses no session"` over the Go and Markdown files (not tests, not the `_lym`, `.lym` and `.scratch` trees). My context did not show the other callers of `fitRefusal` or any twin sentence outside the files I changed.

I created no throwaway repositories.
