```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F1–F4 fix change set against its surrounding text.

**Findings**

1. **LOW.** Changed text: `internal/gateslot/doc.go`, the "Machine choice" section: "so a figure from before a change to a host's setup keeps runs off that host for at most a day."
   - **Summary:** the sentence is unqualified, but the same change set lets holders' and waiters' figures count every retained run, so an old figure can outlast a day on this machine.
   - **Evidence:** a few lines below, the section says "their run times count every retained run, whatever its age". `ChooseMachine` passes `retained := newRunHistory(p.Records, p.Host, time.Time{})` to `localWait`. A holder's or waiter's old slow figure from before a local setup change therefore still lengthens `LocalWait` and can keep a run off this machine while that holder or waiter is queued.
   - **Possible fix:** scope the sentence to the weighed run's own run time, for example "so the run's own figure from before a change … keeps it off that host for at most a day".

I found no other disagreement in what I checked: the `ChooseMachine` doc, the `historyMaxAge` comment, the `expected` doc, the `TestChooseMachine` rows I saw changed or reasoned over, `_lym/landing/summary.md`, and the `internal/gatecli/doc.go` machine-choice paragraph, which does not describe the age bound or fallback order.

Tool calls:
- `grep -n -A14` on `internal/gatecli/doc.go`: read its machine-choice paragraph, which my context showed only as a single grep hit.
