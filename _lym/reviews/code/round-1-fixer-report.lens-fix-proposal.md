```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (F2–F7, plus F1's proposed parts).

One finding.

**LOW: F5, the new `checkRecur` call in `Store.Rename` (`internal/boardengine/rename.go`).**
A refused rename tells the caller to do what they just tried, and names a slug that no entry holds.
`Rename("upkeep", <24 characters>)` passes a copy carrying the target slug to `checkRecur`. The refusal therefore reads `note "abcdefghijklmnopqrstuvwx" recurs, and its slug leaves no room … way forward: rename it with `lym board rename``.
The length refusal just above it in `Rename` says `pick a shorter target slug`.
`RenamePastTheLimit` asserts only the `holds at most 23 characters` fragment, so no test depends on the rest of the message.

No breakage found in the other proposals:
- **F2:** an all-`lym` row takes no override, and an unread level still files, which matches the behaviour before the row.
- **F3:** of the outsider-mark reads I saw, only the triage guard refuses on it, so marking the filed task blocks nothing.
- **F4, F6, F7:** no breaking case.
- **Non-operator writes of guarded fields:** the grep showed no system write of a recurring note's guarded fields that the new gate would now block. I judged this from the matched lines and did not trace their callers.

Tool calls:
1. One grep over `internal/boardengine` for writes to the guarded fields, plus `isDone`'s body, because my context held neither.
