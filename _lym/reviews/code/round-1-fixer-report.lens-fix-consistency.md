```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F3 change set for sibling/twin inconsistencies.

Findings:

1. **LOW** — `internal/shuttlecli/run.go:193-198` (new `deathCause` key) has no test or help-text twin.
   - `TestRunCmd_APIErrorEnvelope` (cli_test.go:757-818) pins `apiError` on an api-error outcome and its absence on done. Nothing pins the new `deathCause` key.
   - The `lym shuttle run` help (run.go:87-89) documents `apiError` only for outcome `api-error`. The fix makes it also appear on a died run, next to `deathCause`.
   - The rubric says a missing test for a single key is not a finding unless a break corrupts state or ships wrong code. A dropped `deathCause` key does neither, so this is LOW at most.
   - The stale help text is a sibling a reader would notice. Mention `deathCause` and the died case there if you touch it again.

Everything else agrees:
- The `summary.md` edits match F2 and F3.
- `DeathCause` is documented consistently in `doc.go:64`, `run.go:299` and the `wait.go:2159` log line.
- The new `wait_test.go` fields default to empty, so the existing died rows now also pin "no death cause".

No throwaway repositories created.

Tool calls:
1. grep for `apiError`/`deathCause` across .go/.md/.yaml: to find twins of the changed key.
2. grep for `apiError` in the CLI and `DeathCause` in non-test Go: to find where the key and field are documented and read.
3. grep for `apiError` in `internal/shuttlecli/cli_test.go` and the CLI sources: to locate the envelope test and the help text; my context had neither.
4. Read `internal/shuttlecli/run.go` lines 80-95: to see the help text that documents `apiError`.
