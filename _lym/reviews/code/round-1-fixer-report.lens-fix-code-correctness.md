No findings.

Walk-through of `preflightGate(location)` with concrete inputs:
- Hub with tiers and no `tier0`: `ConfigDirs(location)` runs inside the closure, `LoadConfig` returns a config, `RequireTier0()` returns the refusal.
- No `gate.yaml`: `LoadConfig` returns `ErrConfigAbsent`, mapped to `nil`.
- Other load failure: returned unchanged.
- Bolt checkout not statable at wire time: `ConfigDirs` now runs at each call, matching the drift closure.
- Callers: one, `wiring.go:969`, now passes `location`. No test calls `preflightGate`.
- Imports: `errors` still used; `fabricengine` and `lymcwd` already imported by package `loomcli`; `configengine` no longer referenced in the file.
- Compile: `go vet ./internal/loomcli` passed.
- Tests: the fix added none.

Tool calls: none; the context held every changed file, the grep output and the vet result.
