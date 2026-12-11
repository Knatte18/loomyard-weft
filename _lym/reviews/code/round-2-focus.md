---
round: 2
focus:
  - "In internal/stopclass/actions.go, compare the `off`, `halts` and `full` cells of each action row with what the decision record asks for. Where two rows cover the same config key (for example beam.max_runs, beam.gate_host, the beam.triage_* keys or a gate tier's farm key, set directly or through a profile or project), do they give the same answer? Do TestDecide_ActionRows in internal/stopclass/stopclass_test.go and the block between the lym:autonomy-table markers in docs/overview.md match the rows?"
  - "In contracts/orchrole/orch-role.md, follow an adopt at each autonomy level, one the operator decided and one the orch decided. Does the role say what happens to the runs taken over, when they resume and on whose word? Does that agree with the adopt and resume rows in internal/stopclass/actions.go, and with the shell guard keeping `lym adopt --take-hold` from every session?"
  - "Search the shipped texts for rules that give an action to the operator alone, or to the orch only on the operator's word, with no autonomy level: CLI help and refusal strings (internal/boardcli, internal/boardengine), stencils under contracts/stencils, skills under plugins/ly/skills, internal/heddleengine/glossary.md, package docs and docs/overview.md. Does each agree with the action table's cell?"
  - "Check the claims the help of `lym beam autonomy` (internal/beamcli/autonomytable.go), _lym/landing/summary.md and docs/overview.md make about the verb against its code: from which worktrees does it run, and is it listed where the other beam verbs are listed?"
---

The entries cover the table rows, the adopt safeguard, and the texts and claims that have to agree with the table.
