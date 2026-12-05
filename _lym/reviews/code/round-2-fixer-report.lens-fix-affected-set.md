1. LOW: `internal/gatecli/scope.go:89` and `scope.go:485` still say "each edited tier" and "an edited tier" in the plural; `sc.editedTiers` stays a slice, so the plural is not false.

No other site still describes the old behaviour; the spec and pattern entries match the new behaviour.

Calls: 2 greps for "higher tier", "edited tier", "covering it" and "edits a test file" across `*.go`, `*.md` and `*.yaml`.
No throwaway repositories created.
