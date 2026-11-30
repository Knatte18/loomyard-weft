```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix, rerunning the searches for findings whose premise is a set.

**Left unchecked:** none. I searched for F1, F2, F3, F4/F6/F7, F16/F17/F28 and F25. I judged F10, F20, F22, F23 and F24 from context, with no search.

**Findings:**

1. **LOW**: `internal/gatecli/pair.go` `readFarmToken` (new) and `internal/gatecli/farm.go:104-111` (changed line 109).
   - The fix made `readFarmToken` the token-file reader for `ensureFarmToken` and `startFarmListener`, but `runFarmListen` still reads, hex-decodes and length-checks the same file itself.
   - The token file therefore has two parsers with two differently worded refusals ("holds no farm token" and "holds no token").
   - F7's premise was that the two readers apply different rules. The rules now agree, but the twin remains.
   - `pattern/PATTERN-sole-parsers.md:3`: "Each on-disk format has one parser".

2. **LOW**: `pattern/PATTERN-sole-parsers.md:20`, the added bullet.
   - Only the stored pairing joined the list. The task also adds the farm listener's state record (`listener.json`, read only through `farmlisten.ReadState`), and this fix added a field to it (`token_sha256`).
   - Line 22 says "A format another task adds joins this list with its sole parser", and the list already holds a comparable record ("The plan-ahead record").

The other sets are covered:
- **F2:** the only production spelling of the `wsl` line is `farmwire.WSLAsRoot`. The remaining literals are test expectations.
- **F3:** `pair_integration_linux_test.go` spells none of the three names any more.
- **F4/F6:** every caller of `liveListener` and `startFarmListener` is updated.
- **F16:** both `farm.enabled` refusals carry `roleClause`. The other refusals without it that the search found (`redfirst.go`, `cardfixer.go`, `tierrun.go:399`) are untouched by this fix and out of scope.
- **F25:** both paths to the carried-cap line (tier via `command.go:138`, build via `build.go:66`) have an asserting row.
- **F28/F17:** no other doc became false.

Tool calls (6), each a repository-wide search my context did not hold:
1. Spellings of the `wsl` command line (F2).
2. Literal farm path names in Go files (F3).
3. `lym config gate` refusals without a role clause (F16).
4. Callers of the listener and token functions (F4, F6, F7).
5. Docs and scripts mentioning the deploy or the farm listener (F28, F17).
6. Paths to the carried-cap line, and the sole-parser list's references (F25, F1).
