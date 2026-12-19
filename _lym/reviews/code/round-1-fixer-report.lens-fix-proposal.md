```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as proposed (F1, F2, F4, F5; F3 was reworded, so it is outside this lens).

**MEDIUM: F1's proposed Septim tier 2 "not available" does not hold up against the sources the fixed report now uses**

- **Changed text:** `docs/research/bench-tier-times-neve-septim.md`:
  - the Figures row `| 2 | Septim | not available | …`
  - "Septim's tier 2 is not available: a `finalize` row names no tier, so a Septim row with one tier run cannot be told apart by tier."
  - the Answer's "Septim's tier 2 has none."
  - `_lym/landing/summary.md`'s "no tier 2 figure for Septim"
- **Problem:** The reason is true of report rows only. The fixed report now takes Neve's CPU and tier 2 figures from run records, and run records name the tier of each `finalize` run.
- **Evidence:** `_bolt/.lym/gate/runs/*-tier2-*.json` holds 40 records with a Septim host and `scope_form: "all"`. The newest ones shown have `gate_key: "finalize"` and `tier_list: [2,4]`, one file per tier. For example, slug `tenter-bump-v0-12-0`, start 2026-12-18T20:23:33+01:00, host `septim`, 209.5 s, 45889 passed, 0 failed. Passing runs before 2026-12-16 are there too, such as `tent-login-outside-session` on 2026-12-15 (169.5 s, 44492 passed).
- **What follows:** A reader is told no Septim tier 2 time exists, while the same kind of source used for Neve holds one, plus earlier ones to compare against. The report should either give such a figure, or say that it limits Septim's tier 2 to what `lym gate report` rows show and that the run records do hold `finalize` tier 2 times.

No finding on F2, F4 or F5.

Tool calls:
1. `find` and `jq` over the `*-tier2-*.json` run records, filtered to Septim and whole-tree: my context held no Septim tier 2 records.
