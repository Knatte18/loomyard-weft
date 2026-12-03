No findings. My lens was fix-consistency.

- **Cross-reference:** `internal/gatecli/doc.go:521` ("So does a call with no `--host`…") still reads correctly after the narrowed line 520, since it inherits the same "each tier run a rule keeps on this machine" scope.
- **Twin comments:** a search for the over-claim across `internal` and `docs` (`reads beam.gate_host`, `keeps each tier run`, `empty reads`) found no remaining copy. The only `gate_host` claims are:
  - `farmroute.go:125`
  - `farmroute.go:162`
  - `doc.go:505`
  - `doc.go:520`
  - `doc.go:521`
  - the `cli.go:224` host field comment
- **Research notes:** `docs/research/README.md:241` and `docs/research/farm-dotnet-live-trial.md:9` say "asks the farm for stays on this machine". That still holds under the narrowed reading, and the review rejected them.
- **Line length:** the two new lines are about 117 characters of text, under the 120 limit.

No throwaway repositories created.

Tool calls (2 of 6):
1. `grep` for the over-claim phrases across `internal` and `docs`. My context did not show the other files.
2. `grep` for the other `--host` and `gate_host` statements in non-test Go files and docs. My context did not show those sibling comments.
