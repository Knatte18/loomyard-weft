```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the reviewer's proposals that the fixer applied as proposed (F1, F2, F3, F5, F6, F7).

**LOW: F1, `writeSettledRow` in `accountrow.go`.** The unconditional refresh sends requests that nothing under the lock uses.
- `SetAccount` reaches `settleRow(rowPin, ...)` and `settleRow(rowFresh, ...)`. Setting a letter ends in `resolveSetting`'s non-auto branch, which never calls `judgeAccounts`.
- Since the change, `lym claude account set b` still calls `refreshStaleReadings` on every hub candidate before the lock.
- The case: an operator pins a worktree to a letter while several hub accounts are idle and stale. The verb now blocks up to 5s on requests whose readings it never uses.
- The request is now outside the lock, as F1 asked, so nothing stalls the other row writers. The cost is latency and token use on a verb that did not have either.
- The reviewer flagged this as unverified, and the code confirms it is real. The setting is only resolved inside the closure, so a skip would need it resolved first. The fixer did not note the cost in the doc comment or elsewhere.

**LOW: F3, `docs/reference/claude-accounts.md` around line 333.** The new bullet sits between the status-line bullet and the next one, which begins "The status line also stamps its launch…".
- That next bullet now follows the endpoint bullet. "The status line" still names its subject, so it is not wrong, but it reads as a continuation of the wrong paragraph.
- The new bullet's "an account judgment" is internal vocabulary the reference does not otherwise use.

**No findings**
- F5: rounding cannot make `mergeUsage` drop a window. A round-up gives a later reset, which `mergeUsage` accepts. The `both-windows.json` resets are unchanged, and the gate passed.
- F5 red-check: the test failed with the rounding broken, per the transcript.
- F2, F6, F7: doc-only edits, and the description validator accepted the F2 change.

Further tool calls: none. The context already held every changed file.
