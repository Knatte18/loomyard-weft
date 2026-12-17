## Batch 01-module-and-tier-check, attempt 1

lymnet/ now exists with its go.mod (no requirements yet); the root go.mod requires and replaces it.
A module test opens with tiercheck.Require(t, N) from github.com/Knatte18/lymnet/testkit/tiercheck.
The card gate's comment lint ran a cold fixer that rewrote comment lines on disk, so read edited files again after a gate.
The failure messages in cmd/lym/tierpurity_test.go's tierPurityFailures still name only tiergate.Require;
they lay outside card 1's targets.

Reads:
- `internal/impactset/guards.go`: RequireImportPath, ModuleRequireImportPath, FileTier and RequiredTier
- `internal/testkit/tiergate/tiergate_test.go`: requireChecks table that holds both tier checks to the same rows
- `go.mod`: lymnet require line and replace directive, and the module versions lymnet must match
