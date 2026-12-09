```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the amended board entry.

**Per decision: the changes that build it**
- G1, a new lens `fix-code-consistency` for Code-Review alone that takes over the set re-run, with the study's text: built by C1 (`internal/lenses/template.yaml:371-381`). The text departs from the study's proposal (`docs/research/lens-fan-overlap.md:170-180`). It keeps `fix-affected-set`'s "When these findings exceed your tool-call cap, rerun the searches for the most severe findings first" and does not fold that clause into "most severe findings first". G6 licenses this.
- G2, the `fix-code` fan becomes `fix-code-correctness`, `fix-code-consistency` and `fix-proposal`: built by C2 (`template.yaml:448-451`).
- G3, `fix-consistency` and `fix-affected-set` stay as they are for the plan and discussion fixers: kept. The diff leaves both lens texts (`template.yaml:344-348`, `364-370`) and the `fix-discussion` and `fix-plan` fans (`433-442`) untouched.
- G4, update the docs and tests that name the `fix-code` fan's lenses: built by C3 (`config_test.go:359`, `374`, `393`). The repo-wide grep in context found no other doc or test naming the fan's member lenses. `internal/loomengine/template.yaml:21` and the loomengine, hardenshed and configreg tests name only the fan, so nothing is left stale.
- G5, set the study's `status` and `outcome` to what landed: built by C5 (`docs/research/lens-fan-overlap.md:7-11`, `docs/research/README.md:86`).
- G6, the operator's quality point that the merged lens keeps every check of `fix-affected-set`: built by C1. Every clause of `fix-affected-set` appears in the new lens: the set premise, the per-finding search rerun with one tool call, every member covered, the cap fallback to most severe first, and the unchecked list. "docs" is added to the set kinds. C4 is offered as its guard.
- `Added after Discussion` entries: none in the record.

**Per change: the decision it traces to**
- C1, new lens text in `template.yaml`: G1 and G6.
- C2, `fix-code` fan rewired in `template.yaml`: G2.
- C3, lens count 38→39, `fix-code` fan size 4→3 and fan order in `config_test.go`: G4, forced by C1 and C2.
- C4, four phrase pins for `fix-code-consistency` in `config_test.go:443-448`: no goal point asks for a test that pins the lens's wording. The record asks only to update the tests that name the fan's lenses, and C3 already does that. The summary (`_lym/landing/summary.md:19`) justifies C4 by G6, but G6 asks for the text to keep the checks, not for a test. Traced to none.
- C5, preamble and index outcome in the research docs: G5.

**Findings**

1. Severity LOW, class `scope`.
   - Location: `internal/lenses/config_test.go:443-448`.
   - Summary: the phrase pins on the `fix-code-consistency` lens prose trace to no goal point. No change C1 or C2 makes forces them, and no `Pattern-Departure:` trailer explains them.
   - Evidence: the record's Goal (`_lym/discussion/decision-record.md:20-28`) asks only to "Update the docs and tests that name the `fix-code` fan's lenses". The summary's own justification is at `_lym/landing/summary.md:19`.
   - Overlap: this is the same hunk the rubric's test-economy bullet on assertions over static prose covers (`pattern/PATTERN-test-speed.md:336`), so it may merge with the code-tests lens's finding.

No other scope finding: every goal point has a change that builds it, and no other change goes beyond the goal.

Tool calls: none. Throwaway repositories created: none.
