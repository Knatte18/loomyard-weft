```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I found one stale twin of the F1 change and nothing else.

**LOW — `_lym/landing/summary.md`, "What changes → When"**
- The text says "`ReserveAccount` and `ReserveLaunchRoom` refresh their candidates before they take the session ledger's lock, so no request runs while the lock is held."
- The F1 fix added a third site that refreshes before a lock: `writeSettledRow` (`accountrow.go:120`), ahead of the hub account file's lock.
- A reader of the description would still read the endpoint request as moved out of the session ledger's lock only. The description says nothing of the account file's lock, and nothing of the extra request a non-auto row now makes.
- Suggested change: add a clause that `writeSettledRow` likewise refreshes before the account file's lock.
- The `**Door:** one-way` edit (F2) matches the spec text, and `lym loom validate-description` returned ok.

**Checked, no findings**
- F5: the `1796821199` literal and the "fraction dropped" wording now occur only in `selfreading_test.go:34`. That line describes the rebuilt answer's resets, which have no fractions, so it is correct. `selfreading_test.go:36` is updated, and the fixture `five-hour-not-started.json` still holds `12:59:59.747607`, which rounds to 13:00:00.
- F1: every other `updateAccountFile` closure (`accountswitch.go:105`, `accountkeeper.go:84`, `restoreRow`) does no judgment inside it. `accountswitch.go:86` judges before its lock. Every `judgeAccounts` caller inside `writeSettledRow`'s lock is now covered by the pre-lock refresh. `launchroom.go:91` and `accountreserve.go:52` already refreshed before their locks.
- F6: the new wording of `accountWindows` and `statusLineWindowLengths` agrees with the `readWindow` use at `accountverbs.go:445`.
- F3: the new bullet in `claude-accounts.md` matches the code's ten-minute span, the darwin keychain skip, the no-renewal rule, the log-on-failure behaviour and the once-per-span rule.

Tool calls:
1. grep for `1796821199`, `12:59:59` and `fraction` in the claudeengine package — to find stale twins of the F5 value; my context did not show the test's other lines or the fixtures.
2. grep for `refreshStaleReadings`, `judgeAccounts(` and `updateAccountFile(` — to find any other lock closure that reaches a judgment; my context did not hold the other callers.
3. Read `accountswitch.go:80-125` and `accountkeeper.go:70-110` — to confirm their locks hold no judgment; my context did not show these files.

No throwaway repositories created.
