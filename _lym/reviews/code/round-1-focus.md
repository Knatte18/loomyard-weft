---
round: 1
focus:
  - "internal/raddleparser/check.go and proposal.go: does the risk-settled-invalid check reject every case the commit message lists, and does risk-uncarried pass a settled risk without letting a still-open risk through? Check how landed is read from the board and main."
  - "internal/raddleparser/check_test.go and fixture_test.go: do the new tests assert independent literal values, and do they stay few and broad against the test-economy rule?"
  - "contracts/stencils/raddle/raddle-template-agent.md, contracts/stencils/loom/loom-rubric-raddle-review.md and contracts/specs/raddle-proposal-spec.md: does the text carry each of the four board entries' ideas (fewer larger parts with a stated reason per split, unlanded-task risks as depends_on, settled_risks listing, darn from a Sketch light and solid only for data risk with a plain-note darn keeping two rounds, a part bundling unrelated changes split instead of raised to solid)? Does the stencil, the rubric and the spec agree on the settled_risks field and its shape?"
  - "internal/lenses/template.yaml, sets/*.yaml and config_test.go: does each rewritten lens (coverage, code-tests, test-gaps, guard-reach, and the language layers' test-gaps) follow the rubric's test-economy rule, and does config_test.go pin the new coverage and code-tests sentences exactly as the YAML now reads?"
  - "Commit messages and repository rules: check for tooling names in changed repository documents and doc comments, and whether the docs the repository's constraints name for this kind of change landed in the same diff."
---

Seed focus drawn from the decision record's four board entries and the diff's file list.
