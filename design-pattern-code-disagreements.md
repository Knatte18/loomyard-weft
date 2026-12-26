# Settle where PATTERN texts and the code disagree

`pattern-code-disagreements` · Task · enhancement, pattern · draft

Depends on: [`security-threat-model-page`](design-security-threat-model-page.md)

`pattern-shorten` (`e779db993`) left each mismatch where it was not plain which side is right. The list stands in that commit's message, under "It is not plain which side is right in these" and in the paragraph on two other texts after it.

## The change

1. For each, read the code, its history and the rule's reason, and decide the right side.
   - The code has a deliberate reason: the text follows it, stating the exception with its bound.
   - The code breaks the rule by accident: fix it here when small, else file a note of type `bug`.
   - Never widen a rule or an allowlist only to make a mismatch go away.
2. `pattern/PATTERN-daemon-wakeups.md` now states exceptions to the backoff rule that the old text gave only as intervals in a list. Decide for each whether it is an exception, from the code.
3. `pattern/PATTERN-peer-join.md`, on linking through a relay and over SSH: compare with the version before `e779db993` and with the code, and restore any rule on who a machine admits that was lost. This matters most, since it guards who may join.
4. Keep every file within the size cap.

The change description gives each mismatch, the side chosen and why.
