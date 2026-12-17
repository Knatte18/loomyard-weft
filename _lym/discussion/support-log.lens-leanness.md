```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content that should move or be cut.

1. **MEDIUM — Open risks, third bullet.** The line "a family whose kept flows cost more than its bar must cut further steps, never raise the bar" is a binding rule, not a risk.
   - Evidence: it governs how each task meets its bar. Plan-Write reads Open risks only as something to raise with the parent, so a rule left there can get lost.
   - Fix: move it into D10's decision text, where the family bars are set, and drop the bullet.

2. **MEDIUM — Acceptance criteria D1.** "The board holds the seven tasks with the `depends_on` of D1's table" cannot be checked against this run's landed change. D1 itself says the parent files the tasks.
   - Evidence: a motif run ends as a Sketch, and the tasks are filed after it.
   - Fix: reword it to what the record shows, for example: D1's table names seven tasks whose file sets are disjoint across B to F. Leave the board filing to the parent.

3. **LOW — D2's list of registration keys.** It names nine current template keys, which is a perishable list of current consumers.
   - Evidence: prose rule "Don't pin a perishable specific". Plan-Write enumerates the call sites itself, and the rubric's "do not flag" covers enumeration that belongs to Plan.
   - Fix: say "every family-named registration folds into those shapes" and drop the key list. It may move to relevant.md as file pointers.

4. **LOW — Scope "Out" bullet "New in-process git reads in `internal/gitrepo` (D8)".** It restates D8.
   - Evidence: the "say it once" rule.
   - Fix: cut the bullet. D8 already scopes it out.

5. **LOW — Auto-mode assumptions, fourth bullet ("The four tier2 tests stay…").** It restates D7 ("The four tier2 tests stay as they are") and D10's rationale.
   - Fix: cut it.

6. **LOW — Notes for the plan writer, first bullet.** It repeats the measurement command and the cost-line reading that Constraints' first bullet already states.
   - Fix: cut it, or reduce it to a pointer to Constraints.

7. **LOW — Acceptance criteria, last bullet.** "Expected values come from literals… never from the code under test" restates the shipped test-economy rule, which binds every task anyway. It is also the only criterion that names no decision.
   - Fix: cut it, or fold "tier0 rows for each new loomcore rule" into D3, D5, D6 and D7, which already partly say it.

8. **LOW — Acceptance criteria D8, the `Review:` half.** "The change descriptions name no read moved in process" adds nothing beyond the mechanical half: no gitrepo method added and no pinned-list line added.
   - Fix: cut the `Review:` sentence.

9. **LOW — D10's rationale.** "Today's overlap of 1,933" and the sum arithmetic are deliberation. The plan writer needs only the bars.
   - Fix: keep one clause, "the shared templates make the package total lower than the family sum". The arithmetic is already in the support log's Turn 2 and Turn 3, so it can stay there.

10. **LOW — Support log, Interview Turn 3 against the Question ledger.** Questions 1 to 5 and their picks appear twice. This matters less because Plan-Write doesn't read the support log, but the duplication is still there.
    - Fix: keep the recommended answer and the alternatives in Interview, and keep only the pick and reason line in the ledger.

No further tool calls made.
