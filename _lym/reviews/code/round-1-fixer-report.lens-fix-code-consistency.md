```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix change set (F1–F4) for consistency with its surroundings and rerun each finding's set search.

Unchecked sets: none. I reran the search for each finding:
- **F1:** searched for docs listing the report's row fields.
- **F2:** searched for trace sites that log `"pinned"`. `farmroute.go:283` is the only one.
- **F3:** searched for the old list of host values. The only other matches are `chooser.go:117,127`, which list machines rather than `beam.gate_host` values, so they are out of the set.
- **F4:** searched for other `TaskSettingChain(prime, "")` callers with an error branch. There are none.

Findings:

1. **LOW** — the gatecli package doc's Report section was not updated with `farm_first_runs`.
   - Concerns: the F1 change in `internal/gatecli/report.go`, which adds `farm_first_runs` to each row, to `reportCmd`'s Long help and to `runReport`'s doc comment.
   - Summary: the twin listing of row fields in the package doc, `internal/gatecli/doc.go` under `# Report`, still names every row total except `farm_first_runs`.
   - Evidence: `internal/gatecli/doc.go:913-920` lists the tier runs, carried and partly carried tiers, wall time, slot wait, launch time, `no_verdict_runs`, `toolchain_crashes`, `partly_carried` and `abandoned_*`, and says nothing about farm-first placements.
   - Fix: add one line there, for example: `farm_first_runs` counts the tier runs that farm-first placed on the farm for its free slots.

Tool calls beyond context:
- Bash grep for each finding's set (old values list, report field docs, `"pinned"` trace fields, empty-slug `TaskSettingChain` callers): my context held only the files the review named, not the tree-wide sets.
- Bash grep of `gatecli/doc.go` for report field names, of `readFarmSetting` callers, and of `docs/overview.md` for the report: I needed to find the doc that lists the report fields.
- Read of `internal/gatecli/doc.go:905-934`: I needed the Report section's full text, which my context lacked.

I created no throwaway repositories.
