---
round: 2
exclude_lenses: []
focus:
  - "`_lym/discussion/decision-record.md` D2, D5 and the acceptance criterion on unchanged tmux call sequences: for each function D2 extracts, which named test holds its tmux calls across the extraction, and does that test reach it? Check against the scenarios in `internal/testkit/tmuxrec/scenarios_test.go`."
  - "`_lym/discussion/decision-record.md` D7: for each test it deletes, does a kept test hold every critical fault the deleted one held, by the definition in the test-economy rule? Include `internal/reedcli/smoke_lifecycle_test.go` (recovery from a removed reed.json, refusal of a worktree name tmux would rewrite) and `internal/reedcli/removedetach_test.go`."
  - "`_lym/discussion/decision-record.md` D4, D5 and D6: can the merged flows run as written? Settle which subtests may share a tmux server given server-wide options and key bindings, how subtests that set environment variables, the working directory or a process-global gate run, and whether anything folded into `internal/reedcli/cli_integration_test.go` changes the working directory."
  - "`_lym/discussion/decision-record.md` Acceptance criteria against Scope, D1, D5, D6 and D7: does every test one section keeps survive the others, and does every test that moves have one stated destination?"
---
