---
round: 1
focus:
  - "internal/loomengine/tapestry.go, config.go and pattern/PATTERN-config-layers.md: does every comment or doc that still says no local override can turn the plan writer's lens forks off now say the opposite, and does `loom.discussion.lenses` stay guard in code and prose?"
  - "internal/loomengine/tapestry.go TapestryConfigSpec: is `plan.lenses` the only key whose category changed, and does the local layer still bar the two plan fan keys and `plan.auto_accept`?"
  - "Local-layer value handling for `tapestry.plan.lenses`: a profile or `run_settings` value naming a fan that `lenses.yaml` does not define must be refused by the loader or at Plan-Write (internal/loomengine/twill.go, plan.go), and `\"\"` must yield a plan written with no forks and no fork authorization (internal/shedrecipe/entries_planwrite.go). Does the diff leave either path broken?"
  - "docs/overview.md near the tapestry.plan.lenses sentences: do the two added lines match the code, and do the surrounding lines (the `tapestry.yaml` key list, the guard descriptions) still agree with the key now being open?"
  - "internal/configreg/configreg_test.go: the classified-keys table and the local-layer refusal row were changed. Do they still check what their names say, and was any assertion widened or removed beyond the one this key's change needs?"
  - "Operator decisions in the record: the diff must not change profile `lean` or the hub's profiles.yaml. Check that no file in the range does."
  - "Commit message and docs for names of the tooling in repository documents the diff adds or changes (pattern/PATTERN-config-layers.md, docs/overview.md, Go comments)."
---

Small diff across five files. The main risk is a stale guard claim left elsewhere, or a value check the opening bypasses.
