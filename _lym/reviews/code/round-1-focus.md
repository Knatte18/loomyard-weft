---
round: 1
focus:
  - "Role coverage: `internal/agentconfig/template.yaml` skills list. Does every role that picks an entry's recipe, profile or bundle load `board-policy`, as `internal/heddleengine/placement-rules.md` requires? Check the roles the diff leaves out (`agent`, `intake`, `discussion`, `plan`) against what each actually does."
  - "Retired name: after `contracts/orchrole/role-triage.md`, is any live prompt, stencil, role text or doc still naming `ly:board-policy`? Separate live uses from the retired-name handling in `internal/agentconfig/reinterpret.go` and its tests."
  - "Note-filing lines in `contracts/stencils/darn/darn-template-write.md` and `contracts/stencils/loom/loom-template-plan.md`: do they state the `depends_on` rule through `lym board set-deps`, with no existing rule in either stencil weakened or contradicted? Is the wording consistent between the two?"
  - "`internal/shuttleparity/seats_test.go` fixture change: does a bare skill name now install in the location both engines read? Does the `plugin == \"\" || name == \"\"` guard still reject malformed names? Does the `t.Fatalf` way-forward text match the new behavior?"
  - "Commit-message claims and change description against the diff, including the Merge danger door and blast radius for a change to role skill lists and stencils."
---

Seeded from the committed diff over the review range and the decision record's `## Goal` entry.
