# Fix a deadlock between the session ledger and account file locks

Two processes on one machine could deadlock on the per-user session ledger's lock and a hub's `accounts.json.lock`.
`ReserveAccount` and `ReserveLaunchRoom` read the account file while holding the ledger's lock,
and settling a worktree's row holds the account file's lock while it reads the ledger.
Since the ledger is per user, one such pair stalled account choice on every hub of the machine.

Both reservation paths now read the account file before they take the ledger's lock.
The one remaining nesting is account file first, then ledger.

## Design decisions

- `admitAndReserve` takes the accounts kept for orchs as an argument instead of reading the account file itself.
  Its comment and the package doc state the lock order.
- The set of orch accounts is now read before the ledger's lock is taken,
  so an account file change made in between is not seen by that admission.

A new subtest of `TestClaude_ReserveAccount` covers both reservation paths.
It holds the account file's lock from the first clock reading under the ledger's lock,
and fails if that holder cannot then take the ledger's lock.

## To check

A process still running an older build keeps the old order, so it can still deadlock against another process until restarted.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
