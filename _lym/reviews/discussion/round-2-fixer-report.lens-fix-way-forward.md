```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward: checked the ways forward the F2 fix added to D4 and D2 of `_lym/discussion/decision-record.md`.

No findings.

- The new D4 step says `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one case through the real mode. The coder can do that: each of the test's three cases (`NoUnprivilegedUserNamespaces`, `NoSubordinateRange` and `NoUIDMapPackage`) already runs through the real server start. Each one also already gets the `ProbeMachineExit` refusal of a machine that cannot start a runner, which is the clause `pattern/PATTERN-gate-farm.md` cites. Any one of them meets the step.
- "Its other cases fold into that case or go": both ways can be done. No D2 table is left that the cases are meant to reach, because D2 no longer lists this family. This matches the line saying no D2 table takes them.
- D5's acceptance criterion says each cited substrate test keeps "the cases D4 names for it", and D4 now names a case for this test. D2's criterion speaks of "each family D2 names as moving", so removing the bullet leaves nothing in it that can't be met.

I made no further tool calls and created no throwaway repository.
