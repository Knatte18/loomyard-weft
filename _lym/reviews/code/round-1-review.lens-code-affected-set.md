```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the affected set found:**
- **`takeBatch` (body changed, signature unchanged).** Its one caller is `internal/landingshed/finalize.go:656`, which is still correct. The doc comment at `finalize_batch.go:107-110` still describes the behaviour. `doc.go:79-84` describes the batch take and lead in behavioural terms and stays correct. No spec, stencil or doc names the symbol. Covered.
- **`takeBatchEntries` (new).** Its callers are `takeBatch` and the new tier0 test, so it is reachable from main and meets PATTERN-test-only-code. Covered.
- **`memberStands` and `standFacts` (new), `batchMember.stands` and `atEntryHead` (bodies changed).** The callers `takeBatch` and `landPrefix` (`finalize_batch.go:654,657`) are unchanged in meaning. The doc comment of `stands` gained "reads end at the first fact", which matches the code. No doc names these symbols. Covered.
- **`judgeBatchGate` and `batchGateVerdict` (new), `leadBatch` and `bisectBatch` (bodies changed).** The doc comments at `finalize_batch.go:224-233` and `311-318` still match the behaviour. `doc.go:84` and `doc.go:135` give the bisection and budget give-up in behavioural terms and stay correct. The loomcli flow tests `TestFinalizeQueue_BisectsAFailedBatch` and `TestFinalizeQueue_LandsABatch` assert behaviour, not symbols. Covered.
- **`chainBisection` (new).** It is reachable through `bisectBatch`. Covered.
- **The repository's rules.** PATTERN-test-only-code holds, since every new function is reached from production. PATTERN-file-length holds: `finalize_batch.go` is 738 lines, under 1000. PATTERN-code-conventions: no new stale name or path. PATTERN-test-speed: each new test opens with `tiergate.Require(t, 0)` and calls `t.Parallel`, and the file spawns nothing. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit messages and departures.** Neither commit in the range (`114096180`, `2ca597469`) carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no test at the base is loosened, and the task is no bug fix. The body of `114096180` claims tier0 table tests per rule and a row where one run does not stand while the others are taken; the diff bears both out (`finalize_batch_test.go:93-187`). Covered.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. A grep across `.go`, `.md` and `.yaml` for the changed and new symbols, plus a grep of `internal/landingshed/doc.go` for batch and bisect wording. My context held no search for docs, specs or other callers that name these symbols.
