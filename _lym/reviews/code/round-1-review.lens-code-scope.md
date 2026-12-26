```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Changes → decision**

| Change | Traces to |
|---|---|
| `fixers-on-sonnet-2026-11-03/report.md`: `status` to `acted-on`, new `outcome` | Goal point 3. The outcome names Bolt commit `0f8402f045d`, whose diff adds `fixer_model: sonnet[medium]` to `arras.yaml`. |
| `test-targets-bench-2026-11-07.md`: `status` to `declined`, new `outcome` | Goal point 3, "lost its subject". The outcome names `42172d7c2`. The report proposes nothing to build. |
| `docs/research/README.md`: the two matching index outcomes | Forced by the two changes above. `PATTERN-research-preamble` requires a report's index entry to change with its preamble. It goes beyond the closing line "Change only the reports' `status` and `outcome`", but the constraint wins. |

**Decisions → changes**

- **Point 1, the ten oldest open reports: covered.** Sorting the open reports at the merge base by `date` gives ten, from `tsa-quarry-2026-10-24` to `code-review-cost-per-input` (2026-11-22). The next is dated 2026-12-03. They are the two changed reports plus the eight in the note. A search of the board's entries for each report's name found only the run's own note, so none had to be left out.
- **Point 2, check what became of each: covered, with no diff of its own.** The two outcomes and the eight note items show its result.
- **Point 3, settle those with nothing left: covered** by the two report changes. From what I read, none of the other eight is clearly settled, so I found no missing status change.
- **Point 4, gather the choices left in one note: covered outside the diff.** The board holds one note, `open-studies-choices-202612`, labelled `user`. It has eight items, each with a finding, a choice and a recommendation. The eight reports are unchanged and still `open`.
- **Closing line, only `status` and `outcome`, and no task from a proposal: held.** The report hunks touch only those two fields. The entry this run filed is a note, and I saw no task on the board made from one of the proposals.
- **`Added after Discussion` entries: none** in the record.

**Findings**

None.

**Tool calls**

None. No throwaway repository was created.
