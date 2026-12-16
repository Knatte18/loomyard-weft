---
verdict: APPROVED
---

No finding is kept.
The review range is `f893022d35f57b39169bfec0b68b4e1101d31fef..HEAD`, one commit, `98e93c084`.
The answer key is the decision record's `## Goal` entry, with no `Added after Discussion` entries and no rulings.

## Ground truths

- After the diff, `writeSettledRow` (`accountrow.go:147`) is the only path that holds both locks.
  It holds the account file's write lock and takes the ledger's shared lock through `decideRow` → `pickRow` → `judgeStoredAccounts` (`pickorder.go:351`).
  Its order is account file, then ledger.
- None of the ledger's write holders reaches the account file now.
  Those holders are `recordLaunch` (`sessionledger.go:135`), `takeReservation`, `releaseReservation`, `recordPick` (`pickorder.go:392`) and the callbacks of `ReserveAccount` and `ReserveLaunchRoom`.
  Inside `admitAndReserve`, `judgeAccountsOver` reaches config, the usage records and the sample logs only, and `noLoginRefusal` only formats text.
- `readAccountFile` and `readCacheRecord` take the file's shared lock (`accountstore.go:68-69`, through `state.ReadJSON`).
  Before the fix, that shared lock was taken under the ledger's write lock: this is the inversion the board entry saw.
- No package outside `claudeengine` names either lock file.
- The other `updateAccountFile` callbacks never take the ledger's lock: `restoreRow`, `DropAccount` and `SwitchAccount`.
- The new subtest fails on the inverted order.
  With the account-file read back under the ledger hold, the verb blocks on the holder's write lock until the holder's bounded wait runs out, `tookLedger` is false, and `t.Errorf` fires.
  The subtest has a row for each verb.
  I ran `TestClaude_ReserveAccount` on this tree through `lym gate test ./internal/shuttleengine/claudeengine -- -run TestClaude_ReserveAccount -count=1`, and all 13 tests passed.
- The new reads are wrapped as `claudeengine: read the Claude account file: %w`, the same as the sibling reads in `toldCandidates`, `rowAccount`, `HeldAccount` and `SwitchAccount`.
- The change description's `two-way` door and its `claudeengine` blast radius fit the diff.
  The diff changes no record format, config meaning or stored data.

## Focus entries settled

1. Inversion: fixed, not moved. See the first two ground truths.
2. No code run inside the `updateCacheRecord(ledgerPath)` callbacks reads the account file.
   `readAccountFile` and `readCacheRecord` do take a lock, a shared one.
3. Stale orchs: the read now comes after `toldCandidates` and `refreshStaleReadings`, just before the ledger hold.
   The old read released the file's lock at once, so the judgment was never atomic with the account file.
   The only staleness added is the wait for the ledger's lock, which the change description states.
4. The subtest holds the account file's lock under the ledger's hold and checks that the ledger's lock comes free, for both verbs.
   With the fix reverted it fails, as the sixth ground truth states.
5. The `doc.go` and `admitAndReserve` comments agree with the callers in `accountkeeper.go`, `accountverbs.go`, `accountadmit.go`, `accountrenew.go` and `accountswitch.go`.
   Those callers either read the account file outside any ledger hold or write it without taking the ledger's lock.
6. The `admitAndReserve` signature has two callers, and both pass `orchs`.
   No test calls it directly, and the error prefixes match the sibling code.

## Rejected

- code-correctness NIT on the fixed 5-second `accountFileHoldWait` (`accountreserve_test.go:74`): rejected.
  Detecting a lock wait needs a bounded wait, and a passing run ends on a signal.
  It does not wait the bound out.
  The work left under the hold after the clock read is a few reads, an id and one ledger write, nowhere near 5 seconds, so the bound is no realistic source of flakes.
