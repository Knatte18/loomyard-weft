LOW: the `openBoard` triage wiring in `internal/retrocli/cli.go` has no test; no test in `internal/retrocli` covers `openBoard`, and the intake wiring beside it has none either.
No other finding: F1, F2, F3 and F4 traced clean.
Further tool calls: one `grep` of `internal/retrocli/*_test.go` for `IntakeListing|openBoard|TriageListing`.
No throwaway repositories created.
