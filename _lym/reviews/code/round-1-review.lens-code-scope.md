```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the range to the board entry's goal points and checked for unrequested or missing scope.

**Decisions.** The decision record has no `Added after Discussion` entries, so the board entry's `## What to do` points are the measuring stick:
- **G1:** notify the parent and the writer before `darn.writer_timeout_min` expires, so the limit can be raised or the state written down.
- **G2:** consider a way to extend the deadline of a running row.
- **G3:** consider treating a run waiting on live background shells differently at the deadline, or giving it one final turn to hand over.

**Changes, with the decision each traces to:**
- **C1, shuttle's deadline notice** (42f08156e): `DeadlineNotice` on `Spec`, the `deadlineWatch` state in `Run`, `watchDeadline` in the Wait loop, the parent notice text, the typed session line, the `doc.go` paragraph and `TestWait_DeadlineNotice`.
  - Traces to G1, and to G3's "one final turn to hand over": the typed line gives the session a turn.
- **C2, seat tables pass the notice to their chair** (42f08156e): `seatengine` `Table.DeadlineNotice`, `seatSpec` setting it on the chair alone, the `doc.go` sentence and the `prompt_test.go` assertion.
  - Forced by C1: the darn writer runs as a seat-table chair, so the notice has to travel through the table.
- **C3, the darn setting and wiring** (72f96ac71): the `writer_timeout_notice_min` key in `Config`, `ConfigSpec` and `template.yaml`; the `writerTimeoutMinKey` and `writerTimeoutNoticeMinKey` constants; the negative-value refusal in `LoadConfig`; `DarnTable` setting the lead and the limit key; the `doc.go` and `spec.go` comments; the `config_test.go` and `spec_test.go` rows; the `configreg_test.go` key list.
  - Traces to G1: it is what makes the darn writer and its parent get the notice. "So the limit can be raised" is met by the parent notice naming `darn.writer_timeout_min`.
  - The `configreg_test.go` edit is forced, since `TestModules_EveryTemplateKeyClassified` requires every new template key to be listed.
- **C4, comment re-wrap** (c967fb49f): line breaks in comments in `darnengine/config.go`, `doc.go` and `spec.go`, `seatengine/doc.go` and `shuttleengine/deadline.go`.
  - Forced by C1 and C3: the range's net diff shows only added lines in those files, so the commit re-wraps comments the range itself added.

**Decisions, with the changes that build each:**
- **G1:** C1, C2 and C3 together.
- **G2:** no change builds it. The entry asks only to consider it, and the change description's "Design decisions" says the running session's deadline cannot be extended, with the reason. That is a considered decline, so no scope finding.
- **G3:** C1 builds the "final turn to hand over" branch. The "treat differently at the deadline" branch is declined in the change description's "Design decisions", which is acceptable for a point the entry asks only to consider. No scope finding.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and the two "consider" points are either partly built (G3) or declined with a stated reason (G2).

Tool calls:
1. `git show --stat` of c967fb49f, 42f08156e and 72f96ac71: my context had the range's net stat but not which files each commit touched, which I needed to place C4 and split C1 from C3.
