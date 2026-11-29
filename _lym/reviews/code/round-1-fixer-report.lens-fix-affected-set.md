```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fixes cover every member of each finding's set.

Findings left unchecked: none.

- **F1:** the report parser's cause-line case was searched.
- **F2:** `tests`, `summarized` and `crashed` are all cleared by `block = packageBlock{}`.
- **F3:** judged from context. `outputAboveHeader`'s only caller is `failuresSection`.
- **F4:** judged from context, from the parser consumers the parent's grep listed.
- **F5:** every `failBatchFixture` caller is in `batchfail_test.go`, which uses the stand-in, or at the two sites in `batchfail_integration_test.go`, which both set `Git = nil`. The other `failBatchInput{` constructions are production code.

Findings:

1. **LOW**, `internal/gateslot/runlog.go`, the `ReportedFailures` doc comment ("complete is false when the report may leave a failure out: it was cut ..., or one of its tier or guard runs names no such failure").
   The report can leave a failure out while `complete` is true. A package with a failed test gets no package-level entry of its own, even if its binary then crashed.
   Evidence: `internal/gatecli/counters.go` `observePackageOutcome` appends the package failure only under `case event.Action == "fail" && !c.failedPackages[event.Package]`.
   The positional supplement is then skipped (`if complete && len(failures) > 0 { return failures }`), although the `ParseVerifyRun` doc says a package identity covers a crashed binary that hides unrun tests.
   `summary.md`'s Open risks states this gap, but the two doc comments do not. The comment should either narrow its claim to the two conditions it checks or state the exception.

I found no gap from the gate's cause lines (`internal/gatecli/tierrun.go`: timeout, process cap, memory lines). A package the gate itself kills prints no `FAIL` line, so the positional read would not name it either. This rests on reading the code, not on a run.

Tool calls:
- grep for `failBatchInput{` and `failBatchFixture(` in `internal/websterengine`: my context lacked the full list of construction sites.
- grep for cause appends in `internal/gatecli`: my context had no view of where report cause lines come from.
- `sed -n 140,236p internal/gatecli/tierrun.go`: my context lacked which causes a tier run records beside named failures.
