```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** check the `finish` guard change (`r.pytest == nil` in `internal/gatecli/invocationresults.go`) through the fix-code-correctness lens.

**No findings.**

Traced inputs:
- **Pytest counter, `MkdirTemp` fails:** `dir` and `junitFile` are both empty and `pytest` is non-nil. `finish` no longer returns early, flushes, then calls `readInvocation("", exit)`. `os.ReadFile("")` fails, the unread cause is recorded, and exit 0 or 5 becomes 1. Any other exit passes through unchanged, as intended.
- **Pytest counter, normal run:** `junitFile` is set, so the path is the same as before the fix.
- **Vstest counter, `MkdirTemp` fails:** `pytest` is nil, so the early return still holds and the console counts stand.
- **Other counters (go-json):** `pytest` is nil with an empty `Results`, so the early return still holds.
- **Pytest counter without `results: junit`:** `internal/gateslot/tiers.go:345` refuses a `CounterPytest` tier whose `Results` isn't `ResultsJUnit`. The new branch is therefore reached only on the `MkdirTemp` failure.
- **`discard`:** it is a no-op when `dir` is empty, so the extra path leaves nothing to clean up.
- **Callers:** `finish` has the single caller `internal/gatecli/tierrun.go:815`, and its signature is unchanged. When the command can't be rendered, `runCommandStep` calls `discard` and never `finish` (`tierrun.go:801`).
- **Tests:** the fixer added none. The review allowed that, since no seam makes `lymtemp.MkdirTemp` fail. No test was added that could pass with the defect in place.
- **`sources.txt`:** the change is text only, and the reader takes fields 0–2 only, as the review states.

Throwaway repositories created: none.

Tool calls:
1. Bash grep for the callers of `finish`, `startInvocationResults`, `ResultsJUnit` and the `pytestCounter` constructor, plus `readJUnitResults`. My context lacked the call sites and the empty-path read.
2. Read `internal/gatecli/tierrun.go:790-824`. My context lacked `finish`'s caller.
3. Read `internal/gatecli/counters.go:160-179`. My context lacked where the pytest counter is built.
