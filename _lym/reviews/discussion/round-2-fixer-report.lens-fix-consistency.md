```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency lens: checking whether the changed text agrees with the sibling decisions, criteria and cross-references it touches.

1. LOW — decision-record.md:103, D4 Bound, "…and nothing else changes", next to the new mixed-rule text at lines 104-115.
   The new text adds a `verifytree` call that removes one command's entry from the record. Webster's and Weaver's sites call it before they halt, so the verified-tree record changes too. The Bound sentence the fix left in place still says nothing else changes beyond never rerunning, bisecting or fixing a budget-only result, so it now contradicts the lines right below it.
   Evidence: line 103 "Bound: a budget-only result is never rerun, bisected or handed to a fixer at any site that reads `verifytree.Result`, and nothing else changes." Against that, the new text says "it drops that command's entry through a new `verifytree` call that removes one command's entry from the record". The Constraints line "`verifytree.Verify` keeps the one verify path" still holds, since the new call is no verify path.

2. LOW — decision-record.md acceptance criterion D4, lines 172-174, against the new mixed-rule text.
   The new text says both Webster's and Weaver's sites drop the command's entry so that a resume runs the gate again. The criterion asserts the resume rerun only at Webster's verify gate, so Weaver's half of that change has no criterion. The review asked for the Webster row alone, so this is LOW. A reader comparing the rule with the criterion will see the gap.
   Evidence: the new text, "Before either site halts on a carried budget finding, it drops that command's entry", against the criterion, "at Webster's verify gate, a resume after that halt runs the gate again rather than skipping it."

The other changes agree with their surroundings:
- The new D2 line matches D3 lines 66-68, "its package keeps a budget finding from its first measurement beside the failure".
- D3's "takes the existing path under D4's rule for a mixed result" points at a rule D4 now states.
- The support-log lines 25 and 27 speak of budget-only as a verdict class, which the changed D4 keeps, so they are not stale.

Tool calls:
- One grep of support-log.md and decision-record.md for "budget-only flag", "budget-only" and "nothing else changes". The support log was not in my context, and I needed the changed record's line numbers.

I created no throwaway repositories.
