```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff's changes force outside the lines they touch. Every member of the affected set is covered, and I have no findings.

**Per change, the set I found:**

- **`paneReed` gains the `onFirstKey` and `firstKey` fields, and `SendKey` runs the hook once** (`internal/shuttleengine/run_test.go:2786-2798`).
  - Users: the "two concurrent sends" subtest (`run_test.go:2929`) and `gatedRunWithNotice` (`run_test.go:2876`).
  - `hold_test.go:564-651` only has a local variable called `paneReed`, of type `*echoReed`, so the type change doesn't reach it.
  - When the hook is nil, `SendKey` behaves as before, so the two-sends subtest is unchanged. Covered.
- **`gatedRunWithNotice` starts the notice from the first key and holds the writer's second turn end until the notice returns; its doc comment is updated** (`run_test.go:2842-2903`).
  - Its only callers are the two calls in subtest "a send beside a gated re-prompt" (`run_test.go:2960` and `:2965`). A grep over Go, markdown and yaml files found no doc, stencil or fixture that names it.
  - The baseline call with an empty notice closes both channels, leaves `onFirstKey` nil and makes `afterNotice` return at once. The `Attempts == 1` baseline therefore still behaves as before. Covered.
  - The helper still returns `(Result, *paneReed, error)`, so callers see no signature change.
- **The test's doc comment and the order assertion change** (`run_test.go:2906-2910` and `:2977-2979`).
  - No doc, spec or stencil names the test or subtest. The only references are in `run_test.go`.
  - The rubric's "Loosened checks" rule doesn't apply: the old check allowed the notice at index 1 or 3, and the new one requires index 3 and forbids index 1, which is stricter.
  - The "Tests still check what they say" rule: the doc comment's new claim that the notice "waits out the re-prompt … types after it" is what the new assertion checks. Covered.
- **The repository's own rules.**
  - PATTERN-test-only-code: the new code is only in a `_test.go` file. Covered.
  - PATTERN-test-stand-ins: `paneReed` stands in for reed, which is outside this module and is a fake the existing code already uses. Covered.
  - PATTERN-test-speed: no new test was added, and the subtest keeps its `tiergate.Require(t, 0)`. Covered.
  - No other PATTERN entry covers a test-file edit.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit messages and departures:** the commits in the range carry no `Pattern-Departure:` or `Loosened-Check:` trailer, and nothing in the diff needs one.
- **Stencil wording:** the diff changes no stencil.

Tool calls:
1. A grep over the repository for `ConcurrentSendsTypeInSequence`, `gatedRunWithNotice` and `a_send_beside_a_gated`. My context had no repo-wide search for docs, fixtures or other callers that name the changed test and helper.

I created no throwaway repositories.
