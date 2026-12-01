# gate: failure report cuts the findings list at seven lines

`gate-report-cuts-findings` · Note · bug, gate

## Seen

A gate run failed, and its failure report cut the list of findings at seven lines (issue #338).
The remaining findings (broken links) showed only after a second gate run.
An agent fixes what the report shows, so a cut list costs one extra gate run per hidden batch of findings.
(task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`)

Checked on main (2026-12-01): no cap of seven lines exists in `internal/gatecli` or `internal/gaterun`.
`failureReportLines` caps a whole report at 80 lines and its closing line counts what was cut.
`failureLines` (`internal/gatecli/counters.go`) keeps only the first eight lines of one failure, with no marker that lines were dropped.
That per-failure cap is the likely source: a single failing test that prints a list of findings loses the tail silently.
Not confirmed against the reported run.

## Idea

Print every finding, or state how many were cut and name where the full list is, for the per-failure cap too.
