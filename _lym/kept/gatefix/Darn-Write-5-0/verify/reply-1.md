# Reply to report-1

## Fixed

- `internal/sandboxhub.TestJudge/UnsetOfParentOfGuardKey`: the test named `loom.code.fixer_fan` as the guard key the refusal reports.
  The judge reports the first non-none entry under the key in sorted order, which is `loom.code.auto_accept`.
  The test now expects that key. It still asserts a specific key and the guard category, so nothing is loosened.
- `cmd/lym.TestSandboxCoverage_AllModulesCoveredOrExcluded`: the new `sandbox` module had no `**Covers:**` tag and no allowlist entry.
  I added an `excludedModules` entry with a reason.
  A sandbox scenario would need a second sandbox hub that the caller's hub lists, which no suite builds.

Both fixes are in one commit.

## Left

- `internal/shuttleengine.TestProviderSeamImportRule/RealModule` fails in the `lym gate test --gate darn-write` re-run.
  The report does not list it, and my edits did not cause it.
  It reports that `internal/sandboxhub/configrules.go` imports a concrete engine, `internal/shuttleengine/codexengine`.
  Clearing it means either routing the codex module name through `internal/shuttleengines`, or exempting that file in the rule.
  The first changes the design and the second changes a Shared Decision, so I changed neither.
- The same re-run reported two failed tests in the guard tier0 run but listed only one in its failure report.
  I did not find the second.
- `lym gate test --gate darn-write` does not lint comments.
  I did not run `lym loom lint-comments`, and my edits touch no comment lines.
