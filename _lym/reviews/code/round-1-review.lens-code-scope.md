```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to a decision and each decision to the changes that build it.

**Per change**
- **C1:** `docs/research/run-time-savings-study.md:9-15`, the preamble `outcome` now records rank 3 as declined, with the reason and figures. It traces to A1 and carries G2's read.
- **C2:** `docs/research/README.md:524`, the index entry's outcome now matches C1. It traces to A1, which asks for the README index entry to be updated.

**Per decision**
- **G1** (Goal: let the Bouncer's verify pass replace round 2): no change builds it. A1 drops it ("The run changes no code"), and A1 wins over the entry, so no finding.
- **G2** (Goal: first read the 31 round-2 BLOCKING findings and classify each one): built by C1, which gives 14 open, 8 introduced, 8 missed and 1 MEDIUM fixed in part, totalling 31. C2 repeats it in short form.
- **A1** (Added after Discussion, 2026-12-11: drop the code change, record the read under rank 3 as declined with the figures, update the README index entry): built by C1 and C2. The diff contains no code change; `git diff --stat` shows only these two files.

**Findings:** none.

Not a finding: A1 asks for the read to be recorded "under rank 3", but the diff puts it in the preamble's outcome, not the rank 3 section body. `PATTERN-research-preamble` says a change that declines a study "leaves the rest of the report as it was" (`pattern/PATTERN-research-preamble.md:369-370`), and a constraint wins over the record. The outcome names rank 3 explicitly, so the read is recorded under rank 3 in the place the rule allows. The change description gives the same reason (`_lym/landing/summary.md:342-343`).

No tool calls. No throwaway repositories created.
