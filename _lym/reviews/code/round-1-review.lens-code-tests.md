```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Per behaviour: the test that pins it, or none**

1. `tierlint.FileFailure` keeps the tier rule's outcomes (missing `Require`, `Require` not first, an `Example` function, two tiers, a tier tag, a negated tier tag, a retired spelling, a platform term only, `TestMain` and helpers, a function inside a string literal). Pinned by `TestFileFailure_FixtureSources` (`internal/tierlint/lint_test.go:300`). The table moved unchanged, rows and pass/fail values included, so no assertion was loosened.
2. `FileFailure`'s exact failure text for a missing `Require` and for two tiers. Pinned by `TestLint_ChangedTestFiles` (`internal/tierlint/lint_integration_test.go:259-261`).
3. `FileFailure`'s parse-failure branch ("does not parse"). None. The branch was moved, not added, and the old table had no row for it either. The gap is old, so I raise no finding.
4. `Lint` checks only the changed `_test.go` files, uncommitted edits and untracked files included. It skips `testdata`, non-test files and deleted files. Pinned by `TestLint_ChangedTestFiles`, through the `a_test.go`, `new_test.go`, `testdata/fixture_test.go`, `helper.go` and `gone_test.go` rows.
5. `Lint` with an empty base means HEAD, and an explicit base widens the range. Pinned by the `AgainstHEAD` and `AgainstAnOlderBase` rows (`lint_integration_test.go:267-268`).
6. `Lint` orders its output by path. Pinned by `AgainstAnOlderBase`: without the sort, `ChangedPaths` would put `old_test.go` before the untracked `new_test.go`, and the row wants `a, new, old`.
7. `Lint`'s error returns, from `ChangedPaths` on a bad base and from a read that fails other than not-exist (`internal/tierlint/lint.go:164-166`, `:178-179`). None.
8. `runLints` `case gateslot.LintTiers`, and `lintWayForward[LintTiers]`. Pinned by `TestRunLints_TierRule` (`internal/gatecli/failurereport_integration_test.go:54`).
9. `runLints` reports a failed lint step as "could not run". Pinned for the shared path by the existing `lintFailedRun` row (`internal/gatecli/failurereport_test.go:222`).
10. Config load accepts `tiers` in a key's `lints` (`internal/gateslot/config.go:531`). None. The only row that loads lints successfully, "a key's lints load in order" (`internal/gateslot/config_test.go:336`), lists `pattern, comments`. Reverting the `&& lint != LintTiers` term fails no test, because `TestRunLints_TierRule` calls `runLints` directly and never goes through config.
11. The refusal message for an unknown lint names `tiers`. Pinned by the "an unknown lint" row (`config_test.go:334`).
12. `lint-tiers` verb: the findings envelope and exit code 1 on a break, success on a clean tree, and `--base`. Pinned by `TestLintTiersCmd_OverARepository` (`internal/loomcli/linttiers_integration_test.go:131`).
13. `lint-tiers` verb's error envelope when `tierlint.Lint` fails (`internal/loomcli/linttiers.go:83-85`). None.
14. `lint-tiers` takes the lightweight wiring and never refuses on run-id. Pinned by `TestVerbUsesLightweightWiring` ("LintTiers", `internal/loomcli/wiring_test.go:802`) and the `TestResolveRunID` row (`internal/loomcli/arm_seed_test.go:57`).
15. `lint-tiers` is registered on the loom command. Pinned only indirectly, through `TestRenderPrompts`'s stencil text; no test runs the command through the parent tree. It is a one-line wiring change, so I raise no finding.
16. `impactset.BuildConstraint` (renamed, now exported). Pinned by the existing `FileTier` tests and by the TierTag rows of `TestFileFailure_FixtureSources`.
17. `tierlint.TestFunctions` (exported) and its callers in `cmd/lym`'s `llmtier_test.go` and `tierpurity_test.go`. Pinned by the MainAndHelpers and BenchmarkWithRequire rows, and by the guards, which run over the whole tree.
18. Stencil and doc wording (the `gatefix` and `webster` stencils, the `PATTERN` files, `docs/overview.md`, the template comment). This is static prose, so it is exempt. The edited `TestRenderPrompts` assertion was already there before the diff.

**Findings**

- **MEDIUM, design.** `internal/gateslot/config.go:531`: config load now accepts the new lint name `tiers`, but no test row covers it.
  - Evidence: `internal/gateslot/config_test.go:336`. The only successful lints row lists `[pattern, comments]`.
  - Breaking the acceptance would refuse every hub that opts in, and no test would fail.
  - Fix: add a `tiers` entry to the "a key's lints load in order" row, or add a sibling row.
- **LOW, design.** `internal/tierlint/lint.go:164-166` and `:178-179`, with `internal/loomcli/linttiers.go:83-85`: `Lint`'s error returns and the verb's error envelope are not covered.
  - Evidence: `TestLint_ChangedTestFiles` and `TestLintTiersCmd_OverARepository` only drive successful `Lint` calls.
  - Fix: add a row to `TestLintTiersCmd_OverARepository` that passes `--base` with a revision that does not resolve, and assert exit code 1, `ok: false`, and an error that names the failing `ChangedPaths` call.

Tool calls:
1. Searched the `gatecli` and `gateslot` tests and the remaining tests for "could not run", for lints rows, and for references to `lintWayForward`, `LintTiers` and `lint-tiers`. My context did not show which existing tests cover the lint error path and config acceptance of `tiers`.
