```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals the fixer carried out as proposed (F1, F3, F4).

**1. BLOCKING: a cut report drops failing tests of a package it names only partly**
- **Changed text:** `internal/runplan/verifyparse.go`, the supplement loop `if !reportedPackages[f.Package] { add(f) }`, and its doc sentence "then only for packages the report names none of".
- **Case:** pkg/a fails TestA and TestB, both with plain contiguous output. The report names `pkg/a TestA:` and is then cut before TestB. `ReportedFailures` returns `complete=false`, but `reportedPackages["pkg/a"]` is true, so the positional `pkg/a.TestB` is discarded. No package identity stands in for it.
- **Evidence:**
  - `internal/gatecli/failurereport.go:31` sets `failureReportLines = 80`, and `counters.go` keeps up to `failureLines = 8` lines per failure. About nine verbose failures therefore cut the report.
  - The base code listed every one of them from its `--- FAIL:` header.
  - The new row "a cut report is completed…" only covers a package the report does not name at all.

**2. MEDIUM: a crashed binary with a named failed test loses its package identity**
- **Changed text:** `ParseVerifyRun`'s `if complete && len(failures) > 0 { return failures }`.
- **Case:** TestA fails, then the binary panics outside any test, or `TestMain` or a background goroutine kills it. The report names only `pkg TestA`. `counters.go` `observePackageOutcome` adds a package failure only when `!c.failedPackages[pkg]`. The positional read, which would add `pkg` through `crashed || !summarized`, never runs.
- **Contradiction:** the unchanged doc comment still says a package identity "covers a test binary that crashed (a panic, a fatal error, a timeout) or exited before reporting its result. Such a binary hides every test it never ran." That no longer holds for a log with a report.
- **Record:** `summary.md` Open risks admits the behaviour, but the code comment states the opposite.

**3. MEDIUM: the report's first 8 lines replace the output that held the assertion**
- **Changed text:** `verifyparse.go`, `Tail: capTail(r.Lines)`. This also decides F3's branch: `failuresSection` no longer reaches `outputAboveHeader` for such a test.
- **Case:** a test writes eight or more `t.Log` lines and then calls `t.Errorf`. `counters.go` `observeTest` keeps only the first `failureLines` (8) lines, so the report, and now `Tail`, holds the logs and not the error.
- **Before:** in the gate's log the parser's `Tail` was empty for such a header, and `outputAboveHeader` quoted the last 40 lines above it, which included the error.
- **Reach:** the loom verify gate's fixer findings lose the message. `failuretrace.Locations` also loses its `file:line`, since it reads `Tail` only.

Tool calls: none; the context already showed everything these cases rest on.
