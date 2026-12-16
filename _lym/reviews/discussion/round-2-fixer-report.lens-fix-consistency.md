```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for agreement with the sibling text around it (fix-consistency lens).

**LOW — `_lym/discussion/support-log.md`, Question ledger Q12, left as it was**
- **Summary:** the fixer applied the F14 entry, so Scope and Open risks changed, but Q12 still describes the old state.
- **Evidence:** Q12 still reads "(open, parent): whether creel's machine mail moves onto peer links in this task. The record keeps it on Slack and lists it under Open risks."
  - The new Round 2 note says "The added entries for F14 and F15 are now applied to Scope and Open risks".
  - The Open risks line about machine mail is gone from the decision record.
- **Result:** Q12 is now stale twice: it is no longer open, and it is no longer listed under Open risks.

**LOW — `decision-record.md`, D11 tier1 criterion, left as it was**
- **Summary:** the criterion still calls the port "the farm-user port", which no longer matches D11's new default rule.
- **Evidence:** the criterion still reads "on a WSL distribution with no farm user the first run records the farm-user port and no mode … and keeps that port".
  - The fix removed "The exception's run records it as for a farm-user machine".
  - D11 now gives 2222 to "a WSL distribution with a farm user, or with neither a farm user nor a recorded mode".
  - The same criterion's new line ties 2222 to WSL, not to farm-user machines.
- **Result:** "the farm-user port" names a rule that no longer exists. It is now the WSL default port, 2222.

**LOW — `decision-record.md`, the `PATTERN-test-stand-ins` bullet under `## PATTERN changes` (shortened to fit the 280-character cap)**
- **Summary:** the shortened wording no longer says what the current PATTERN entry says.
- **Evidence:** the bullet changed from "drive that module or move the test there" to "drive that module or test there".
  - `pattern/PATTERN-test-stand-ins.md` says "When it cannot, the test belongs in that module."
- **Result:** "or test there" drops the instruction to move the test, so the declared text reads as a different rule. A wording such as "or move the test" would fit the cap with less loss.

Tool calls made: none. My context already held every file and passage I checked.
Throwaway repositories created: none.
