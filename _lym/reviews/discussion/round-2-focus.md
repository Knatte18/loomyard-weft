---
round: 2
exclude_lenses: []
focus:
  - "D11 of decision-record.md and its acceptance criterion: does the prescribed `go run ./cmd/testtiming -redundancy -pkg ...` command run as written? Check the package pattern spelling, the tag set against the header of docs/benchmarks/test-redundancy.md, which tiers the run then judges, and what evidence shows it reached each named package."
  - "D3, D5 and D10 of decision-record.md against PATTERN-test-stand-ins and docs/research/no-fake-other-modules/webster-shed.md: is any test double the record keeps or newly uses a stand-in for a repository module (scripted master behind `websterengine.MasterHandle`, verify and gate-fixer closures)? Can a real runner and a real `verifytree.Verify` reach the outcomes the D5 flows need without an LLM?"
  - "D4 and D7 of decision-record.md: does every tier1 test in `package websterengine` that builds its own scratch repository (gitwrap, reset, verifygate, batchfail, suspect) have a stated fate that compiles, given that an internal test cannot import the external rig and `internal/hubforge` imports `websterengine`?"
  - "D9 of decision-record.md and its acceptance criterion: does the read of `git_calls` from `lym gate report` identify this run's own call and not another worktree's?"
  - "D3 of decision-record.md and the fifth acceptance criterion: can the rule on tier0 tests and the engine geometry's `Git` field be met by the tests the record keeps, and what checks it?"
---
