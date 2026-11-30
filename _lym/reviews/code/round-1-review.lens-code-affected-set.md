```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens checked what the diff (one new report, plus the hub config edit made outside the diff) forces elsewhere in the repository.

**Per change, the set found:**

- **New report `docs/research/speed/gate-test-parallel-2026-11-30.md`**
  - `docs/research/README.md` speed section, the topic index of studies: **not covered**. The report is not listed. The two most recent speed studies, `gate-cpu-study` and `gate-slot-count-2026-11-30`, each added their own index line in their commits (`c3edbf915`, `d193c1ae0`).
  - `docs/research/gate-cpu-study.md`, "What to do" item 1, which this report follows up: no edit is needed, because the README says a report is not rewritten when the code changes. Covered.
  - PATTERN entries: no declared PATTERN changes, and no PATTERN entry governs research docs. Nothing to land.
- **Hub gate config: tier1 `GOFLAGS` gains `-parallel=12`** (live config, `_bolt` commit `97438ac6e0`)
  - Repository docs, code or YAML that quote the tier1 `GOFLAGS` string (`-p={parallel} -timeout=20m`): none outside the new report. Covered.
  - Stencils and specs naming tier flags: none quote the string. Covered.
- **Commit message of `059f7a1f9`**
  - It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a docs-only diff.
  - It says tier1 ran in 64 to 83 s against the earlier 112 and 121 s without the flag. That comparison sets runs on this branch against the study's runs at another tree. The tree differs: the study counted 2 081 passed and 565 skipped, against 2 088 and 569 here. The study's runs also carried `-debug-actiongraph` and had different runs beside them. This is the claims-of-improvement subject, which the handler covers; it is noted here only as a member of this set.

**Findings:**

1. **LOW, consistency.** `docs/research/README.md`, speed section (lines 176–198): the new report is missing from the research index. Recent studies add their own index line in the same commit. Fix: add a line such as "[gate-test-parallel-2026-11-30](speed/gate-test-parallel-2026-11-30.md) — `-parallel=12` checked in tier1 and tier2 gate runs: walls, flakes and load beside each run, and the tier the flag went into". Evidence: `docs/research/README.md:176-198`, and the listed/missing check over `docs/research/speed/`.

**Tool calls:**
- One grep across `.md`, `.yaml` and `.go` files for the tier1 `GOFLAGS` string, to find any doc, code or fixture that quotes the changed config value. The manifest held only the config and the report.
