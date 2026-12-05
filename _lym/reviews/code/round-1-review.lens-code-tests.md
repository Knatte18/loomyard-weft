```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

- **`impactset.HubModulePath` reads go.mod only for a go-packages row, and `""` for every other row:** pinned by `TestHubModulePath` (`internal/impactset/modulepath_test.go:13-48`). Its rows are go, no go.mod, a go.mod with no module, dotnet and python.
- **`impactset.ModulePath` parses the module line, a leading comment included:** pinned by the go rows of `TestHubModulePath`. It replaces the removed `TestReadModulePath`, which checked the same no-go.mod and header-plus-module cases. Nothing was loosened.
- **The gate failure report reads no go.mod under a non-Go row:** pinned by the `ADotnetRunReadsNoGoMod` row of `TestTierFailedRun` (`internal/gatecli/failurereport_test.go:336-338`). This is a row in the existing broad table, not a new test.
- **The webster verify gate's card hint still gets the module path on a Go hub:** pinned through `internal/websterengine/runlevel_git_test.go:65`, whose fixture moves from `scoper: none` to `scoper: go` so the hint path still resolves.
- **The comment lint reads only the files whose extensions it is handed:** pinned by the new subtest in `TestLint_OverARepository` (`internal/commentlint/lint_integration_test.go:103-111`). It sits inside the existing broad test.
- **A Go hub's comment lint still runs (the go row maps to `.go`, a non-Go row to none):** no test pins it.
  - `gateslot.Config.CommentLintExtensions` (`internal/gateslot/language.go:39-46`) has no assertion anywhere.
  - Every caller's test hands a stubbed `[".go"]` source: `goComments` in `internal/loomshed/verifygate_integration_test.go:25`, `internal/loomcli/lintcomments_integration_test.go:50`, and `internal/testkit/envkit/envkit.go:463`. So none of them goes through the row.
  - `TestConfig_LanguageRowReads` (`internal/gateslot/config_test.go:156-185`) checks `RedFirstMode` and `GoExtras` per row, but not this method.
  - `commentLintExtensionsSource`, which maps `ErrConfigAbsent` to none (`internal/loomcli/roundgate.go:26-38`), is untested too.
- **The landing failure trace reads the module path on a Go row:** no test. `TestNewTracer` passes a zero `gateslot.Config`, whose zero row is `ScopeWhole`, so the module path read is never reached. This is not critical: a wrong trace only misattributes failures in the landing record. Not a finding.
- **The weaver plan-level verify card hint on a Go row:** no test. The weaver fixture's `testGateConfig` (`internal/weaverengine/run_fixture_test.go:33-42`) sets no scoper, and no weaver test asserts `Hint`. The hint is advisory text, not critical. Not a finding.

**Findings**

1. **Severity MEDIUM, class `design`**
   - Location: `internal/gateslot/language.go:39`, `gateslot.Config.CommentLintExtensions`.
   - Summary: no test catches the comment lint going silently off on a Go hub, or reading `.py`/`.cs` files as Go source.
   - Detail: if `CommentLintExtensions` returned nil for the go row, every comment lint call would pass with nothing scanned, the verify gate's included, and badly wrapped comments would land unchecked. Every test of the callers stubs the extension source with `[".go"]` (`internal/loomshed/verifygate_integration_test.go:25`, `internal/loomcli/lintcomments_integration_test.go:50`), so none would fail.
   - Fix: add a `wantCommentExtensions` column to `TestConfig_LanguageRowReads` (`internal/gateslot/config_test.go:165-171`). It should expect `[".go"]` for go and nil for `no-such-row`, plus a dotnet or python row expecting nil.

No narrow tests that a broad test should absorb, and no tautological tests, in the diff.

Tool calls:
- Grepped test files for `CommentLintExtensions`, `commentLintExtensionsSource` and `GoExtras`, and weaver tests for `GateConfig` and scoper: the manifest did not cover what the tests assert about these new symbols.
- Read `TestConfig_LanguageRowReads`, weaver's `testGateConfig` and weaver `Hint` asserts: needed to confirm whether any test reaches the row-to-extensions mapping and the weaver card hint.

I created no throwaway repositories.
