Fixed: every wrapped-break and line-length comment finding in `report-1.md`, in `internal/gatecli`, `internal/gateslot`, `internal/lymdirs` and `internal/runproc`.
Each comment now has one sentence per line, and no line reaches 120 characters.
Commit: `fix: wrap new comments at sentence boundaries under the line-length limit`.

Left: the 18 tier1 failures that ran once the comment check passed, all in `internal/gatecli`.
- Seventeen tests call `lym gate farm pair` with no `--ssh`.
  Callers: `farmrun_integration_linux_test.go:183` and `:801`, and the farm module, route and attempt tests.
  `pair` now refuses with `gate.farm.ssh is empty`.
  Fixing them means choosing how those tests supply an SSH destination or a stand-in for the SSH start.
  That is a test-intent choice the decision record and plan do not make.
- `TestFarmPair` at `pair_integration_linux_test.go:405` wants a refusal naming `lym gate farm pair --ssh ssh://root@<farm machine>:2222`.
  The JSON output escapes `<` and `>` as `<` and `>`.
  Two ways to clear it: have `requireRefusal` compare against the decoded error text, or change the refusal wording.
  Either changes what the test intends, so I changed neither.
