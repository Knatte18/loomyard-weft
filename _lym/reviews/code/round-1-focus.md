---
round: 1
focus:
  - "internal/gatefixer/rowgate.go and internal/shedrecipe/entries_gatefixer.go: does the new guard pass run after the writer and before Code-Review whatever the diff (scope not narrowed to own), and does a failure go to a gate fixer session and never back to the writer?"
  - "contracts/recipes/darn-recipe.yaml, internal/loomcli/gatefixer.go, roundgate.go, wiring.go: is the existing gate fixer reused rather than a new one built, and is the wiring complete at every call site (recipe, slot template, loomcli)?"
  - "cmd/lym/*_test.go and internal/pattern/overview_test.go: the 26 one-line edits to the //lym:only tags. Does each guard still run at Finalize (parent-align finalize kept), is the change uniform across all guard files, and was any guard missed or any check loosened?"
  - "Finalize still runs every tier on the whole tree: does the diff narrow or skip anything there?"
  - "internal/gatefixer/rowgate_test.go and internal/shedrecipe/entries_gatefixer_test.go: do the tests still check what they say, and do they cover the new guard path and its failure routing?"
  - "doc.go and recipe.go comment edits, and commit messages: convention compliance, and agreement with the code."
---

Seed focus from the decision record's change section. Its Scope, Decisions and Acceptance sections are empty, so the goal text is the answer key.
