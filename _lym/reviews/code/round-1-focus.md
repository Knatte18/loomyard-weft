---
round: 1
focus:
  - "internal/dobbyengine/intake.go and internal/boardcli/intake.go: does an outsider's issue stay open on GitHub with nothing imported (no note, no label or comment side effect), and is it reported in both the intake report and the `[dobby intake]` line as waiting for operator vetting?"
  - "internal/boardengine/intake.go, intakeguard.go, task.go, board.go: does any path still create a note marked `outsider_text`, or leave a board entry that triage, sweep or tidy silently skips? Check that removed code has no remaining callers or stale references."
  - "Vetting path (internal/boardcli/intakestart.go, internal/intakeagent/record.go): once the operator vets an outsider issue, does it arrive as an ordinary note triage covers, and is the vetting state detected correctly, including re-runs, repeat intake and an issue that was already imported before this change?"
  - "Tests (intake_test.go, intakestrand_test.go, intakeguard_test.go, triageguard_test.go, dobbyintake_integration_test.go, dobbyintake_realgithub_test.go): do the changed tests still assert what their names say, and was any check loosened or deleted instead of rewritten? Is there a test for the outsider-held case and for the vetted case?"
  - "Contracts, stencils, docs and skill (role-intake.md, autonomy-kind-intake.md, beam-template-intake.md, docs/overview.md, doc.go files, board SKILL.md, dobbyengine/template.yaml): do they agree with the code on the new behaviour, and is any wording about `outsider_text` notes left stale?"
  - "Commit messages and the change description: do they state the departures from the decision record's Idea, and do comments in the diff follow the repository's comment conventions?"
---

Seed focus drawn from the decision record's Seen/Idea and the 27-file diff stat. The record has no Rulings, Decisions or Acceptance sections, so the Goal text is the only answer key.
