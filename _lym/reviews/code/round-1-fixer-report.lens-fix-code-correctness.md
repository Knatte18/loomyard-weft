```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes. The only code change is the merged table test in `parked_test.go`. The rest are doc comments and `summary.md`.

Findings: no findings.

- **beam.max_runs row:** runs a, b and c with `maxRuns = 2`. The resume loop reaches `running >= cfg.MaxRuns` at the third run and breaks, so `[a b]` is resumed. The red-check, with that check disabled, failed with `["a" "b" "c"]`.
- **beam.hub_max_runs row:** runs a and b with `HubSlots{MaxRuns: 2, OtherRuns: 1}`. Run a gives `inFlight = 1 + 0 < 2` and resumes. Run b gives `1 + 1 >= 2`, so `hubCapHolds` is true and the loop breaks, leaving `[a]`. The red-check, with the hub check disabled, failed with `["a" "b"]`.
- **Row independence:** each row builds its own harness and the loop variable is per-iteration under Go 1.22 or later, so `t.Parallel()` is safe.
- **Docs:** the doc-comment edits touch no code, so no caller is affected.
- **Throwaway repositories:** none created.

Further tool calls: none. My context already held every file I needed.
