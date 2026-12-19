```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the F2 proposal the fixer carried out, which deletes the own-user bullet from D2 and adds the `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` clause to D4.

Findings:

1. LOW. The D4 `lymnet/farmserve` tier1 paragraph now contradicts the sentence two lines above the added text.
   - That sentence still reads "the decision cases they hold today, bar the cited cases below, become rows of D2's tables" and covers the own-user tests.
   - The added text says the test's other cases "fold into that case or go" and "No D2 table takes them".
   - Read literally, the earlier sentence still sends `NoSubordinateRange` and `NoUIDMapPackage` to a D2 table, and after the fix no such table exists.
   - Evidence: `_lym/discussion/decision-record.md`, D4, the line that opens "The sshd, namespace, own-user, RAM root, …", set against the added lines.
   - A reader can resolve it, since the added text names the exception. Adding "and, for the own-user refusal test, as said below" or similar wording would remove the conflict.

2. No finding on the "or go" choice, but here are the two cases I built to test it:
   - `NoSubordinateRange`: tier0 `TestSubordinateIDsAreReadByNameOrID` already pins the no-range refusal of `readIDRanges` (`lymnet/farmserve/identity_test.go:34`). Dropping the case loses no rule.
   - `NoUIDMapPackage`: this is the only test that reaches the `mapOwnUserIDs` failure return (`lymnet/farmserve/ownuser_linux.go:88-92`). If that return were broken, the server could go on with unmapped ids. The proposal leaves the choice between folding and dropping to D5, whose Kept list already keeps "A case that guards something critical", so the proposal does not force the loss. The coder applying D5 will need to weigh it.

The premise holds: `ownUserRefusal` and `ownUserNeeds` are pure (`lymnet/farmserve/ownuser.go:85-97`), and the three call sites only wrap an effect's error (`ownuser_linux.go:66, 86, 92`). The D2 acceptance criterion names its families generically ("each family D2 names as moving"), so deleting the bullet leaves nothing stale there. `pattern/PATTERN-gate-farm.md:35-36` cites the test for one clause only, so keeping one case matches D5.

Throwaway repositories created: none.

Tool calls:
- I read `lymnet/farmserve/ownuser_linux.go:55-100` and grepped for "no subordinate range" because my context lacked the three refusal sites and where that message comes from.
- I read `lymnet/farmserve/identity.go:40-80` and listed the tests that reference it because my context lacked the range parser and its tests.
- I grepped `identity_test.go` and the uses of `uidMapProgram` to find which tests cover the dropped cases.
- I read `identity_test.go:16-38` to confirm that `TestSubordinateIDsAreReadByNameOrID` covers the no-range refusal.
