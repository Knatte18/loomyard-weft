---
round: 1
focus:
  - "internal/loomengine/raddletable.go, internal/loomshed/raddlefile.go and raddlewrite.go: in parent mode, can any path file a proposal that was not approved, or one changed after its approval (revision round, resume, gate re-run, a stale approval from an earlier proposal)?"
  - "internal/loomcli/raddleverbs.go and raddle-template-agent.md: does the parent-mode loop work end to end (post expecting a reply, end turn, resume on the answer, apply requested changes, post again, run raddle-approve only on approval), including a refused post or a run with no parent strand?"
  - "internal/loomcli/autonomy.go, internal/loomengine/config.go and raddlewiring.go: how is the mode derived at each autonomy level, with loom.raddle.auto_approve set either way, and for a run already recorded before the change or whose autonomy level changes mid-run? At level off, is the operator's approval unchanged?"
  - "contracts/orchrole/orch-role.md, internal/stopclass/actions.go, docs/overview.md, internal/loomengine/template.yaml: do the instructions and docs agree with the code on who approves, and does any text elsewhere still say autonomy approves a raddle proposal by itself? Is any existing orch-role rule dropped or weakened beyond what the entry asks?"
---

The entry asks for one thing: under autonomy the parent approves before filing, and the level off behaves as before.
The focus entries follow the ways that guarantee could be bypassed, stall, or be described wrongly.
