```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the fixer's change set.

Findings:

1. LOW, `migrateRetiredAccounts` doc comment in `accountmigrate.go`: "A failed step leaves the machine file as the steps before it left it, and the next run retries the migration."
   - This is wrong for a failed `configengine.Unset`.
   - `Set` has already registered the accounts by then, so the next run reads `migratable()` as false, skips the migration, and the retired keys stay.
   - Only a failed seed or a failed `Set` is retried.
   - The retired-key warning still covers the leftover keys, so nothing ships wrong, but the doc overstates the retry.
   - Fix: limit the claim to a failed seed or `Set`.

I traced these paths and found nothing else wrong:
- **Migration order:** with `AccountDir` empty, `migrateRetiredAccounts` returns nil. Otherwise it reads the layers unlocked, takes the lock, re-reads, seeds, runs `Set`, then runs `Unset`. A failed seed or `Set` leaves the file untouched, and a repeat seed merges to the same record. The one-time info line names exactly the keys removed, and the pins sentence appears only when the pins key was removed.
- **`boardcli` caller:** the `boardcli` keeper built with an empty `Worktree` no longer migrates. `CheckAccountNumber` then sees an empty `registered_accounts` and refuses the number, which is the behavior F5 asked for.
- **`expiringQuota` cap, the failing case:** account 1 has seven_day at 98% resetting in 6 days and a five_hour reading that has reset. The fresh five_hour headroom is capped to 2, so its rate is 0.4 per hour. Account 2 has five_hour at 50% resetting in 3 hours, a rate of 16.7 per hour, so account 2 wins. Without the cap account 1 scores 20 and wins, so the new `TestPickAccount` row fails with the defect in place. The parent's red-check also saw it fail.
- **`expiringQuota` cap, other cases:** seven_day is never capped by a five_hour reading, because the cap needs `other.resetsIn >= candidate.resetsIn` and a non-fresh `other`. The existing `TestPickAccount` rows keep their results, since each has only one read window or leaves the other unread and so skipped.
- **`ShowAccounts`:** a blocked or passed-over account prints `no headroom, passed over`, and a headroom account still prints the expiry text. `nextAutoPick` already printed the text only when the account has headroom.
- **Retired-list entries:** an undecodable entry is now logged, and a weight of 0 or less still skips silently.
- **Tests:** the parent's red-checks showed the F4, F13, F15 and F5 test rows and the F11 expectation failing with the code broken.

Throwaway repositories created: none.

Tool calls made: none. The context already held every changed file and the red-check output.
