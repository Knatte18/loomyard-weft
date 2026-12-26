```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed.

**MEDIUM: "A cancelled call's runs are not listed" is not what the code does.**

- **Changed text:** the sentence in `internal/gatecli/doc.go` under `# Report`, the same sentence in `runReport`'s doc comment, and "a cancelled call's runs have none" in the report's Long text (`internal/gatecli/report.go`).
- **What the code does:** `runReport` leaves out only records with `record.Abandoned` set. `writeRecord` sets that field from `e.ctx.Err() != nil` at the moment each record is written (`internal/gatecli/run.go:888`).
- **Concrete case:** a call finishes tier0, or writes a first farm attempt with no verdict at `internal/gatecli/farmroute.go:438`, and is cancelled during the next run. The earlier record is not abandoned, so it gets a `tier_runs` row, and one marked `no_verdict` if the attempt sent something.
- **Accurate wording:** this file already describes it as "the records written after a call was cancelled" (the `reportGroup` comment on `abandonedRuns`). For example: "A run recorded after its call was cancelled is not listed."

The new branch itself is correct:

- Abandoned records are skipped before it.
- The first attempt and the rerun are both written with their send figures.
- No row total changes.
- The only caller of `runReport` is unaffected, since the signature is unchanged.
- The changed `TestGateReport` cases failed with the branch disabled.

Tool calls (2 of 6):
- `grep` on `farmroute.go` for record writes and returns: my context did not show which farm paths write a no-verdict record.
- `Read` of `farmroute.go:374-439`: my context did not show the flow of the first attempt and the rerun.
