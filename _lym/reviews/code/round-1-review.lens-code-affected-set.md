```yaml
lens: code-affected-set
outcome: reported
```

Task: check what the diff's status, outcome and index changes force elsewhere (lens `code-affected-set`).

**Affected set, per change**

1. `fixers-on-sonnet-2026-11-03`, `status` open to acted-on, new `outcome`:
   - Index entry, `docs/research/README.md:99-100`: covered. It agrees with the report and opens with none of the status words, as `acted-on` requires. It leaves out the config key name, which the index allows ("may be shorter").
   - `cmd/lym/researchpreamble_test.go` (five fields, allowed status, index and status agreement): by reading, both sides satisfy it. I did not run it.
   - `docs/research/speed/run-slowness-causes-2026-11-06/report.md:82`, which links the report for its measurement: still true.
   - `concrete-review-findings-2026-11-03` and `review-turn-audit-2026-11-01`, which cite the bench and not its status: still true.
   - Outcomes of other studies that state the same proposal's fate: three index entries not covered, see F1. The entries at `README.md:716` and `:723` say the fixers "still default to Opus", which matches the shipped template, so they hold.
2. `test-targets-bench-2026-11-07`, `status` open to declined, new `outcome`:
   - Index entry, `docs/research/README.md:556-557`: covered. It opens with "declined", gives a reason and agrees with the report.
   - The same test: by reading, satisfied, since the outcome gives a reason after "declined".
   - `fabric-test-speed-remeasure-2026-11-07` index outcome ("63.9 s, not the expected 48 s"): still true.
   - `fabricengine-per-test-times-2026-11-07` and `fabric-test-cuts-remeasure-2026-11-08`, which cite the same `42172d7c2`: consistent.
3. Rule documents: `PATTERN-research-preamble` and the index's "The report preamble" section describe the fields, and neither needs a change. The rule requires the index edit in the same change, and the diff makes it. The directive declares no PATTERN changes, and the diff touches no stencil.
4. Commit message of `93ff02ffa`: no trailer is needed. Its two claims match the reports' new outcomes.

**Findings**

- **F1. Severity NIT, class `consistency`.**
  - **Location:** `docs/research/README.md:549` (also `:679` and `:714`), and the preamble in `docs/research/speed/run-slowness-causes-2026-11-06/report.md:3-12`.
  - **Summary:** these outcomes still list Sonnet Plan fixers as "still open", while the changed entry at `README.md:100` now says the hub runs the Plan-Review fixer on `sonnet[medium]`.
  - **Evidence:** `README.md:549` "Sonnet fixers are still open"; `:679` "Sonnet for those fixers are still open"; `:714` "Sonnet Plan and Discussion fixers and a forked fixer are still open"; against `README.md:100`.
  - **Limit on the fix:** the setting changed on 2026-12-09, before this diff, so the diff exposes the contradiction and did not cause it. All three entries open with no status word, so they belong to `acted-on` studies, outside the ten open reports. The goal's "Change only the reports' `status` and `outcome`" gives no clear licence to edit them here. The handler should weigh rejecting this as out of scope, or leaving it for a board note.

**Tool calls (1)**

- One Bash call read three things my context lacked: the preamble and line 82 of `run-slowness-causes-2026-11-06`, a search for other docs stating the Sonnet fixer's fate or the 48 s figure, and the body of `researchpreamble_test.go` past line 60.

I created no throwaway repositories.
