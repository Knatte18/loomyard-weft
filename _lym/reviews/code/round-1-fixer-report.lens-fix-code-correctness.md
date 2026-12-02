```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 test row, the new `DeathCause`/`APIError` assertion in `TestRun_Wait_Classification`, and the `deathCause` field in `internal/shuttlecli/run.go`.

no findings

- **F1 row:** I traced it from the seeded events `START\nSTOP:what now?\n` with `apiErrorLine` set. The turn end reads `idle-stalled/api-error`, liveness then flips to dead, and the run ends `OutcomeDied` with the stall as the newest non-dead state. `finalize` therefore sets `DeathCause="api-error"` and `APIError="overloaded"`.
- **Red-check:** the fixer's red-check inverted the `!stopped` guard and the row failed at `wait_test.go:443`. With the hook removed outright the row would also fail, because `DeathCause` would stay empty.
- **Other rows:** the new assertion applies to every row of the table. None of the other rows is an api-error outcome or has a session-state stall, so their wanted values stay empty. The gate run with the fix in place passed all 29 targets.
- **`run.go`:** `result.DeathCause` is the field `finalize` writes. It is a string, so `fields["deathCause"]` is a valid map entry for `output.Ok`. The key appears only when non-empty, so every non-stall outcome keeps its output unchanged. No test of the new CLI key exists. The rubric does not count that as a finding, since a break there does not corrupt state or run records.
- **`wait.go`:** the red-check inversion was restored (`git diff --stat` showed only `run.go` and `wait_test.go`), and the two commits `35a536d6e` and `b560dbf6f` contain only the intended changes.

Tool calls made: none. Everything I needed was already in context.
Throwaway repositories created: none.
