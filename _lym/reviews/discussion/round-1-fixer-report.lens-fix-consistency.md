```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-1 decision-record changes agree with the text around them.

1. **LOW** (D4 acceptance criterion, in "Acceptance criteria"): Weaver's plan-level verify is missing from the criterion.
   - The fix now names Weaver's plan-level verify twice in D4: as a whole-verify rerun site that branches on the budget-only flag, and as a halting site ("A row gate, Finalize's, Parent-Align's, Webster's end gate, Weaver's plan-level verify or a darn or burler row's verify, halts on it").
   - The rewritten D4 criterion lists only "`verifytree.Verify`, the landing verify, Webster's verify gate and the queue-batch Finalize".
   - So the twin of the new halting site was left out of the criterion. Weaver's rerun, then verify-fixer path at `internal/weaverengine/verify.go:161-190` is the same kind of site as Webster's.

2. **LOW** (D3, the sentence before the rewritten routing text): it still says the gate call holds slots, but the new routing allows a farm attempt.
   - The untouched line reads "re-run once, together, inside the same gate call and its held slots".
   - The rewritten line after it reads "holds that run's slots: the tier run's own local slots, or its farm attempt".
   - The changed `PATTERN-gate-slot` constraint also reads "the tier run's own slots or farm attempt".
   - For a farm-routed tier run, "its held slots" is now narrower than the rule stated one line later.

3. **LOW** (D5 Rationale, against the changed D5 body): the rationale still says the cutting run's Finalize is where the drop shows.
   - The Rationale reads "the cutting run's Finalize is where that shows".
   - After the fix, only a `finalize` call with neither `--diff` nor `--tier0-base` reports it.
   - Finalize sets `--tier0-base` whenever the merge-in brought parent commits (`internal/landingshed/finalize.go:1346-1348`). It narrows with `--diff` when it merged up to date and another verify passed the tree (`finalize.go:1341-1342`).
   - So the cutting run's own Finalize is often a narrowed call that reports nothing, and the rationale no longer matches the body.

No throwaway repository created. No further tool calls made.
