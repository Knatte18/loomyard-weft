```yaml
lens: fix-code-consistency
outcome: reported
```

Findings: 1 LOW (the package doc was left stale). Every other set checked is consistent.

**[LOW] `internal/shedadapters/doc.go:42`: the package doc does not say the Bouncer judge now wraps `ErrAgentDiedOnLoginReplaced`.**
- The doc states the login-replaced wrapping only under the `MultiLLMProducer` bullet (lines 38-42).
- The F2 fix also made `judgeDiedError` in `internal/shedadapters/bouncerdied.go:19` wrap it.
- The Bouncer bullet starting at line 44 says nothing about judge deaths, so the doc no longer matches the code.
- The fix also moved the function, so any text that places it in `bouncer.go` would be stale. The only references I found are in the code, so I did not check further.

**Sets checked, all consistent:**
- **F1:** `replacedPathLine` is the only matcher literal. The other `tenter:` strings in tests are refusal errors and stderr fixtures, unrelated to the end line.
- **F5:** both `wait_test.go` capture rows now open with `lym tenter:`. No other test builds a replaced-path end-line capture.
- **F6:** no `logger.Debug` capture log remains in `shuttleengine`.
- **F2:** the in-scope producers are `diedError` in `multillm.go` and `judgeDiedError`, and both wrap the new error. The remaining bare-`ErrAgentDied` sites are in Burler, webster and weaver. The summary names them as left out on purpose, so I did not count them as a miss.

**Calls used:**
1. Bash grep for the literal `tenter: ` / `lym tenter: ` in Go files, the bare `ErrAgentDied` producers, the doc mention and any leftover Debug capture log. My context did not hold these searches.
2. Bash `sed` of `internal/shedadapters/doc.go` lines 30-46. My context did not hold that file.

No throwaway repositories created.
