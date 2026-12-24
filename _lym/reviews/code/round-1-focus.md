---
round: 1
focus:
  - "Template values: does every `darn` and `sampler` block in `internal/runprofile/template.yaml` hold the decision record's table for all four profiles, with the `arras`, `tapestry`, `docs`, `research` and `driver` blocks left as they were?"
  - "Text that states the one-round cap: search beyond the six changed files (docs outside `docs/research`, stencils, orch role text, CLI help, package docs, code and test comments) for any statement that is now false."
  - "New wording in the template header and `internal/runprofile/doc.go`: is each claim true against the template, including which perches the `darn`, `sampler`, `tapestry` and `arras` blocks set and where `solid` gets more plan review than `light`?"
  - "Changed tests (`internal/configcli`, `internal/hubreconcile`, `internal/loomcli/wiringfamily_pairbudget_test.go`, `internal/runprofile/runprofile_test.go`): do they still tell apart what their comments say they do, for instance the planted-template string replacements finding the intended blocks, and budgets that distinguish the profile's value from the layered one?"
  - "Commit messages: do they describe what the diff does, and record any departure from the decision record, such as the loomcli test file it names differing from the one changed?"
---

Seed pass, so nothing here is a verdict.
The diff is small: the template values, two pieces of prose and four test files.
The likeliest gaps are a statement of the old cap that was not updated, and a test that passes without still checking its stated claim.
