```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1, F4, F7 and F8, by running concrete inputs through it.

No findings.

- **F7, `guarded` in `internal/gatefixer/rowgate.go`:**
  - I ran it with `attempts=1`, guards always failing and fixers always ending interrupted, so `spent` stays 0.
  - Pass 1 spawns with `spawned` at 0, then 1. Pass 2 spawns with `spawned` at 1, then 2. Pass 3 hits `spawned &gt;= 2` and returns `result, nil` with the existing warning.
  - That is at most attempts plus one fixers per call, and the `spent &gt;= attempts+1` check is unchanged.
  - A fixer whose own-gate rerun fails leaves the loop at once, because `result.Passed` is false.
  - The counter is local to each closure call, so repeated calls don't share it.
- **F8, `resolveGuardsGate` in `internal/shedrecipe/entries_gatefixer.go`:**
  - When `env.GuardCommand(key)` fails, it logs and returns `nil, nil`.
  - `applyGateFixer` then clears `GuardsKey` and `Guards`, so the row builds with no guard pass. This matches the run-time "pass stands" behaviour.
  - The `logger.Warn` call uses the same key/value form as other callers.
  - The allowlist entry in `seam_enforcement_test.go` is used by the new import, so the stale-entry check holds.
  - Test stubs for `GuardCommand` never return an error, so no existing test expected the old refusal.
- **F4, `guardsNoteFormat` in `internal/loomcli/gatefixer.go`:** the constant keeps exactly one `%s` and the trailing blank line, so its `Sprintf` caller is unaffected.
- **F1, `internal/loomcli/wiring.go`:** `gofmt -l` is empty and the file-length ratchet test passed.
- **Not covered:** F7 and F8 added no test, so there was no test-with-defect check to make.

No further tool calls. The review, the changed files and the gate results already in context were enough.
