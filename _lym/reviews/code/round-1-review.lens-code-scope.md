```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the operator decision's goal points, and each goal point to the changes that build it.

**Decisions.** These are the goal points of the board entry's `## Operator decision`. The record has no `Added after Discussion` entries.
- **G1:** the arbiter records its ruling on the run itself, also after the scope closed, and the run's agents and reviewers read it there.
- **G2:** only a ruling's follow-up work reaches the board, as an ordinary note in the task's project, titled by the work, with module labels.
- **G3:** the parent's own closed-scope calls take the same route, and no `Decision for &lt;slug&gt;:` note is filed by anyone.
- **G4:** the change description names each ruling the run received, so the landing keeps the record.

**Per change:**
- C1, the record's `## Rulings` section (`discussionparser/rulings.go`, `identity.go`, `citations.go`, `doc.go`, their tests): traces to G1.
- C2, the arbiter records its rulings (`shedarbiter` `SettleRulings` and `RecordRulings`, `seam.go`, `doc.go`; `loomcli/ruling.go` `arbiterRulingRecorder`; `arbiter.go` `arbiterDepsFor` and `arbiterVerb`; `seam_enforcement_test` import): traces to G1.
- C3, the follow-up note (the `ArbiterFollowUp` shape and its check in `ReadArbiterVerdict`, the `ArbiterNote` fields `Labels` and `InTaskProject`, `FilingFailure`, the project lookup in `boardNoteFiler`, `boardnote_integration_test`): traces to G2.
- C4, `lym loom decision rule` and the closed-scope ways forward (`decisionWayScopeClosed`, the decision help text, the Bouncer's `noticeWayForward` and `escalationReason`, `darnStopWayForward`, the orch role files, the parent directive, the autonomy run-post): traces to G3.
- C5, the landing's rulings (`landingshed` `Deps.Rulings`, `completeSummary`, `doc.go`; `landingdeps` `rulingsSection`; `envkit`; `wiring_seams_test`; the final-summary spec): traces to G4. It appends the list to the landing message and the PR body. The change description file itself does not list the rulings. The landing keeps them, which is what G4's stated purpose asks, so I raise no finding.
- C6, the arbiter template, the darn fragments and write template, and the discussion spec: forced by C1–C4.
- C7, the verb list in `docs/overview.md`: forced by C4.
- C8, the test updates (`darnwrite_test`, `bouncer_decision_test`, `loomengine/arbiter_test`, `call_test`, the `drive_test` fixture, and its switch from `slices.Equal` to `reflect.DeepEqual`, needed because `ArbiterNote` now holds a slice): forced by C2–C4.
- C9, the `DriftVerdict` comment merged with the `Rulings` comment in `landingdeps.go`: forced by C5.
- C10, the reworded `RecordLanding` comment at `internal/loomcli/landingdeps.go:284`: traces to no decision.
- C11, `role-run-calls.md`'s rule for operator feedback after the scope closes, which now files it as a note in the task's project instead of a note for a new task: traces to G3, since it is a closed-scope call the orch files.

**Per decision:**
- G1: built by C1 and C2, with C6.
- G2: built by C3, with C6.
- G3: built by C4 and C11. The pre-record `Decision for &lt;slug&gt;:` route stays (see F2).
- G4: built by C5.

**Findings**

- F1. Severity NIT, class `scope`, at `internal/loomcli/landingdeps.go:284` (diff piece 010, lines 232–234).
  The diff rewords the `RecordLanding` comment, from "records the landing commit in the prime's scratch for the batten run of this worktree's slug. The run's dobby reads it there." to a one-line version.
  No goal point asks for this, and none of the diff's other changes forces it.
  Fix: revert the comment to its base text.

- F2. Severity LOW, class `decision`, at `contracts/orchrole/orch-role.md:245-251` and `internal/orchengine/prompt.go:212-216`.
  G3 ends "no `Decision for &lt;slug&gt;:` note is filed by anyone". Read alone, that clause also covers the route the diff keeps: a parent decision made before the run has a record, filed as a `Decision for &lt;slug&gt;:` note. That route is `orch-role.md:249` with `DecisionNoteTitle`, and `darn-template-write.md:50` and `loom-template-discussion.md:59` still read such notes.
  The change description gives a reason for keeping it ("Pre-record parent decisions keep their notes"). The clause sits in the bullet about closed-scope calls, so the narrow reading holds up, but only the parent can settle which reading the operator meant.
  Fix: leave the code as it is and defer the question to the run's parent.

No tool calls made. No throwaway repositories created.
