```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

**MEDIUM: `bouncerdecision.go#decideVerbs`, the `- none: …` line, together with `bouncer-fragment-decision.md` (F1)**
A marked `decision`-cause brief now contradicts itself about resuming.
- The new line says "report back to your parent session without resuming", and the operator fragment says "skip the resume step below".
- The decision fragment prints `{{.decide_verbs}}` and then, unconditionally, "Then resume the run with `lym loom resume`."
- `answerRoute` still introduces the line with "then record the segment's outcome with exactly one of:", so a "none" entry follows it.
- The new test row asserts only that the `- none:` line is present, so it does not catch this.

**LOW: `bouncer-fragment-decide-operator.md` and `decideVerbs` (F1), after the level is lowered**
The brief is rendered once and keeps saying "Run no circling verb" after the level is lowered.
- The case: the operator sets `beam.autonomy` below full and runs `lym loom resume` without running accept.
- The driver then sends the round to the arbiter, as `summary.md` says ("a level lowered after the escalation sends the round to the arbiter again").
- The arbiter reads a brief that names no verb. Its stencil says "Its decide options still name the verbs that close the segment", which is now false for a marked round.
- Before the fix, the capped fragment named accept there.
- The brief could condition the instruction: no verb while the level is full or unreadable.

**LOW: `sheddriver/drive.go#arbitrate`, `strings.Cut(err.Error(), "; way forward:")` (F12)**
The cut removes any way-forward clause, not only the one that tells the reader to report to the parent.
- The finding's premise covers only the hand-back clause.
- `Judge` also loads configs and the model registry when it is called (the batten comment at `battencli/drive.go:258` says so, and I did not open those loaders). An error from there with an actionable way forward would lose it from the question the parent receives.
- Everything after the clause is dropped too.
- The full text survives only in the stop report's rules.
- Trimming only the `report the stop to the run's parent…` suffix (`sheddriver.HandBackWayForward` as a prefix of the clause) would keep the others.

I built no breaking case for F3, F4, F5, F6, F8, F9, F10 or F11.

Tool calls (2 of 6):
- Grep of `way forward:` literals across the arbiter packages: my context lacked which clauses `Judge` errors can carry.
- Read of `shedarbiter/consume.go`'s refusal: my context lacked whether its verdict-path clause reaches `Judge`. It belongs to `ConsumeAttempt`, so it is not a finding.

No throwaway repositories were created.
