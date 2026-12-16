# Take the hub account file's lock before the session ledger's

Two processes on one machine could deadlock on the Claude account locks.
A reservation (`ReserveAccount`) and a launch's ask for account room (`ReserveLaunchRoom`) judged the accounts under the machine-wide session ledger's write lock,
and while holding it read the hub's `accounts.json` to find the accounts kept for the hub's orchs.
A writer of a worktree's row (`writeSettledRow`, reached by every launch's account settling) does the reverse:
it holds the account file's write lock and reads the session ledger to judge an auto pick.
One process held the ledger and waited for the account file while the other held the account file and waited for the ledger.
The ledger is per user, so every other hub on the machine then queued behind it and no account could be picked anywhere.

## Fix

The account file's lock now always comes first.
`ReserveAccount` and `ReserveLaunchRoom` read the account file, and so the orch accounts, before they take the ledger's hold,
and `admitAndReserve` takes those accounts as an argument instead of reading the file under the ledger's lock.
No other holder of the ledger's lock touches the account file:
`recordLaunch`, `takeReservation`, `releaseReservation` and `recordPick` read or write only the ledger, usage records and sample logs.
The package doc of `internal/shuttleengine/claudeengine` states the order.

## Design decisions

- The order kept is account file, then ledger, since the row writer needs the ledger's contents to decide an auto pick inside its account-file hold,
  while the reservation needs only the orch rows, which a read just before the ledger's hold gives.
  An orch row written between that read and the hold is seen by the next reservation, the same staleness any read of the file already had.

## Tests

`TestClaude_ReserveAccount/AnAdmissionUnderTheLedgersLockLeavesTheAccountFileToItsWriter` runs one row for each of the two verbs.
Its clock, on its first reading while the session ledger's lock is held, takes the account file's write lock and then waits for the ledger's lock, as the row writer in another process does.
Before the fix the verb blocks on the account file, so that holder gives up after its bounded wait and the row fails;
with the fix the verb lets the ledger go and the holder takes it.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
