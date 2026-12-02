```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The doc.go stall section agrees with the change set. Its "failed read keeps the memory" bullet (line 288) names only the child status, stop record, autonomy level and pause record. The new failed-read behaviour is the one carried by `unreadKinds`: a kept stall of that kind is not chased. That behaviour is documented only in the Go comments of `readRunningStalls` and `severeRun`, not in doc.go. A reader of doc.go would not see it. The rubric would rate that as LOW, but it is optional and nothing contradicts it.

Checked and found consistent:
- **Callers of the changed signatures:** every caller of `readRunningStalls`, `readGateStalls`, `overrunBound`, `timingMedians` and `Severe.TimingMedians` takes the new form. The tier0 gate passes with 0 failures, and the beamcli wiring and `runstall_test.go` fake use the context signature.
- **Awake-time comments and doc.go:** these still agree with the code.
- **`unreadQuiet`:** it is set in `runNotices` before every use, and `runNotice` is only reached through `runNotices`.

Throwaway repositories created: none.

Tool calls:
1. Grepped `doc.go` for failed-read, unread and TimingMedians wording and `AwakeSince` in `severe.go` and `stopstall.go`, because my context did not hold `doc.go`'s contents.
2. Read `doc.go` lines 255-295 to check the stall and memory bullets against the change, for the same reason.
