```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Per critical behaviour, the test that pins it**

- The reservation from `AdmitTaskStart` carries the first session's kind and model, and the model-spec resolves to the bare model with the `[medium]` bracket stripped. Pinned by `TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel` (`internal/battencli/accountpick_integration_test.go:121`).
  - Its expected `Darn-Write` and `opus` are literals.
  - They are independent of the code under test: the template default is `writer: opus[medium]` (`internal/darnengine/template.yaml:1`).
  - The base reserved `("", "")`, so the test fails there.
- `FirstSessionOf` routes rows by entry gates, block gates and the discussed flag, and stops at the first writer row or at an unknown engine. Pinned by `TestFirstSessionOf` (`internal/loomrecipe/firstsession_test.go:162`), one table whose rows cover:
  - darn with drift off and on (entry gate skip and sessionless rows);
  - tapestry undiscussed and discussed (block gate pass and skip);
  - raddle;
  - hardener and pawl (no session found).
  - Its expected `ModelKey` values are string literals, not the exported `WriterModel`/`PlanModel` variables, so the test is not tautological.
- The `shedrecipe` registry's engine-name constants and the loom tables' `ModelKey` refactor change no behaviour. The repository's existing registry, recipe and loom table tests cover them, and nothing new is needed.
- `AdmitTaskStart`'s new error paths (board, entry, setting, recipe, model-spec) refuse a start with a backoff. That corrupts no record and no run state and lands no wrong code, so it is not critical, and a missing test for it is no finding.

**Narrow-test check:** the diff adds two tests on different surfaces:
- a tier0 walk over all recipes;
- a tier1 end-to-end run through ledger, account and model registry.

No earlier `AdmitTaskStart` test exists in the package, so neither duplicates another and neither can be merged into an existing broad test.

**Findings:** none.

**Tool calls**
1. A grep of `internal/battencli` tests for an earlier `AdmitTaskStart` test, plus the darn writer's template default. My context lacked both the package's test list and the default model-spec, which I needed to judge redundancy and whether the `opus` expectation is independent.

No throwaway repositories created.
