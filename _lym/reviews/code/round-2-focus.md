---
round: 2
focus:
  - "contracts/stencils/loom/loom-rubric-code-review.md: does the rubric tell a reviewer how to read the decision record's `## Rulings` section, so a finding a ruling settles is not raised again and a ruling never widens scope?"
  - "internal/loomcli/decision.go `decisionReplaceVerb`: when replace is accepted at Finalize, can a `--from` file drop or change ruling blocks that the prior record held, and does a guard like the carry-over one refuse it with a way forward?"
  - "internal/loomcli/arbiter.go `arbiterVerb` and its test: does a test drive a resume verdict with a ruling through `SettleRulings`, including a recorder error and the follow-up note filing?"
  - "Closed-scope routing text in `internal/shedadapters/bouncerdecision.go`, `internal/loomcli/parentreview.go`, `internal/landingshed/fixerrun.go`, `contracts/orchrole/role-landing-halts.md`, `internal/loomcli/doc.go` and `docs/overview.md`: does any still send a call made once the scope closed to a board note for a new task instead of `lym loom decision rule`?"
  - "internal/loomcli/ruling.go `decisionRuleVerb`: are the open-scope refusal text, the write-versus-commit way forward and the ruling ID's finding trimming correct at Finalize, with no status file, and on a malformed Rulings marker set?"
  - "internal/loomengine/arbiter.go `ReadArbiterVerdict`: does it refuse blank or type labels in a follow-up and two rulings on one finding?"
---
