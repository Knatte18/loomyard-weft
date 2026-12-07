```yaml
lens: code-tests
outcome: reported
```

The code-tests lens found nothing to raise: every critical behaviour the diff adds or moves has a test that would fail if it broke.

**Per critical behaviour, the test that pins it:**
- **Interpreter-script deny** (`interpreterWritePattern`, wired into `shellEditPattern`): it guards against a shell route that writes source files. Nine denied rows in `TestRows_PatternsDenyAndAllow` pin it, at `internal/shellguard/rows_integration_test.go:382-390`. They cover the heredoc, inline-flag, here-string-free piped heredoc and `bash -c` scope across python, perl, node, ruby and php. Seven allowed rows, lines 391-397, pin the reads, the script file, the interpreter as an argument and the write call in a grep.
- **Steer and notice text of the shell-edit row:** `TestBuildSettings_MatchesGolden` against `testdata/settings-golden.json`, which the diff regenerates (`internal/shuttleengine/claudeengine/settings_test.go:1180-1188`).
- **Publish row code moved from `rows.go` to `publish.go`:** the 70 existing publish rows in the same `TestRows_PatternsDenyAndAllow` table pin it, and they run against the moved code unchanged.
- **Removal of the `rows.go` entry from the file-length ratchet:** `cmd/lym/filelength_test.go` fails for an entry whose file shrank below it or reached the cap.

**Narrow tests:** none. Every new case is a row in the existing table-driven test, and no new top-level test was added.

**Findings:** none.

Tool calls:
- One grep, to count the publish rows in `rows_integration_test.go` and locate the settings golden test in `settings_test.go`. My context had the diff of the test table but not the existing publish rows or the golden test's definition.

I created no throwaway repositories.
