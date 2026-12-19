```yaml
lens: fix-consistency
outcome: reported
```

Task: check through the fix-consistency lens that the F2 change set agrees with the parts of the decision record around it.

1. **MEDIUM**: the new D4 sentence in `_lym/discussion/decision-record.md` names the wrong background.
   - Changed text: "`TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one case through the real mode (the same background):"
   - Problem: "the same background" refers back to the sentence just before it. That sentence cites `pattern/PATTERN-lym-release.md` for `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`, so the new sentence now credits the own-user refusal case to the release background.
   - Evidence: the citation is in `pattern/PATTERN-gate-farm.md:36`, which reads "`TestOwnUserModeRefusesAMachineThatLacksItsNeeds` in `lymnet/farmserve` holds that." The parenthesis should name `pattern/PATTERN-gate-farm.md`.

2. **LOW**: the new text conflicts with the D4 sentence above it, which was left unchanged.
   - Changed text: "Its other cases fold into that case or go. No D2 table takes them."
   - Problem: the unchanged sentence says the own-user tests "stay, each through the real mode; the decision cases they hold today, bar the cited cases below, become rows of D2's tables." Its exception, "bar the cited cases below", covers only the cited cases. The own-user test's other cases are not cited, so that sentence still sends them into D2 rows. The new text says they fold or go.
   - Evidence: the D4 `lymnet/farmserve` `tier1` paragraph ("The sshd, namespace, own-user, … tests stay…") against the added lines. A fix is to take own-user out of the sentence that sends decision cases into D2 rows, or to widen its exception so it covers the own-user test's other cases.

The D2 acceptance criterion ("each family D2 names as moving") names no families, so it still agrees with the shortened list. The D5 criterion ("each cited `lymnet/farmserve` substrate test keeps the cases D4 names for it") agrees with the new kept case. The support log is an exploration record and is not a sibling the change has to follow.

I made no further tool calls and created no throwaway repository.
