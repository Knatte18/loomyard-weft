```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F8 change set against its surrounding text.

1. **LOW**: `internal/darnengine/template.yaml:3`, the twin of the sentence added to `internal/darnengine/doc.go`.
   - The key's comment still says "the run's parent gets one notice", with no mention of a repeat.
   - `darnengine/doc.go`, `shuttleengine/doc.go`, `docs/overview.md` and `_lym/landing/summary.md` now all say a deadline moved out by more than the lead is warned about again.
   - `watchDeadline` resets `deadlineWatch{}`, so the parent can get a second notice.
   - The comment is what an operator reads in `darn.yaml`.

2. **LOW**: `docs/overview.md:689`, the added sentence "A run whose spec sets a deadline notice also notifies its parent when the run deadline is that lead away".
   - "that lead" and the later "the lead" have no antecedent: nothing in the sentence or the surrounding section introduces a lead.
   - The F6 proposal introduced it ("a deadline notice that lead away" after naming "that lead"), and `shuttleengine/doc.go` names it as the notice's `Lead`.
   - Wording such as "sets a deadline notice, with a lead before the deadline, ..." would define it.

The rest agrees with the code: the comments in `deadline.go`, the `shuttleengine/doc.go` sentence, the summary's retry and clock-time wording, and the `spec.go` and `seatengine` descriptions.

Tool calls:
- One `grep` across `internal`, `docs`, `README.md` and the summary for deadline-notice wording: my context had not shown which other sites describe the notice.
