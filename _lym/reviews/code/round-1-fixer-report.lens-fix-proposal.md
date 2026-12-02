```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1–F4).

**F1 — LOW.** The changed text is `contracts/specs/raddle-proposal-spec.md:60`. The edit is right, but the spec's own example at line 168 now contradicts it.
- Line 168 shows `"cost_line": "the jacquard cell reads too few runs"`. That says what the figure rests on and nothing about why the split stands, so a reader copying it would break the new rule.
- Line 65, `cost.line`, still reads "what the figure rests on". It is the proposal-level `cost` object, not the per-part field, so it correctly stays as it is.
- I did not read line 168's surrounding block, so I can't say whether it is a part's `cost_line` or an excerpt where the omission is fine.

**F2 — no findings.**
- The merged row's own red-check cannot be repeated from my context. The fixer's output shows the merged row failing with one of the two branches in `settledRisks` disabled, so the row covers both.
- The dropped rows covered the no-record-bullet and empty-landed refusals (`internal/raddleparser/check.go:244` and `:251`). They are now uncaught. The rubric exempts a dropped narrow test unless the case guards something critical: wrong code landing, data loss or a corrupted record. A refused settled-risk entry does none of these.
- The kept open-task row covers the one refusal that guards a missing dependency.

**F3 — no findings.** `internal/lenses/config_test.go` keeps one pinned `code-tests` sentence, as the board entry asked. The dropped sentence is no longer asserted anywhere.

**F4 — no findings.**
- `lym loom validate-description` returned `ok: true` for `**Blast radius:** loom`.
- The reworded Tests line in `_lym/landing/summary.md` matches the rows now in `internal/raddleparser/check_test.go`.

Tool calls and throwaway repositories:
1. `grep -rn "cost_line\|saying what the figure rests on"` over `contracts` and `internal`, to find F1's twins. My context held only line 60 of the spec, not the other files.
2. I created no throwaway repositories.
