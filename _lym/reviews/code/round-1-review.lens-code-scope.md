```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points** (from `## Goal` in `_lym/discussion/decision-record.md`; the record has no `Added after Discussion` entries and no rulings):
- **G1.** Take the hub's `accounts.json.lock` and the per-user ledger's lock in one order everywhere, or never hold one while taking the other.
- **G2.** Find each path that takes both locks and fix its order.
- **G3.** Add a test that fails on the inverted order.

**Changes and what they trace to:**
- **C1** (`accountreserve.go:53-57, 62, 79-88, 99`): `ReserveAccount` now reads the account file and computes `orchs` before `updateCacheRecord(ledgerPath(dir), …)`. `admitAndReserve` takes `orchs` as a parameter and no longer calls `readAccountFile`, and its doc comment is updated. Traces to G1 and G2.
- **C2** (`launchroom.go:93-97, 106`): the same hoist in `ReserveLaunchRoom`. Traces to G1 and G2.
- **C3** (`accountreserve_test.go:11-71, 247-285`): the `accountFileHolder` helper, the `accountFileHoldWait` constant, the `holdAccountFileWhileLedgerHeld` hook and the subtest `AnAdmissionUnderTheLedgersLockLeavesTheAccountFileToItsWriter`, with one row for `ReserveAccount` and one for `ReserveLaunchRoom`. Traces to G3.
- **C4** (`doc.go:109-111`): the package doc states the lock order. This is the doc edit C1 and C2 force, and it records G1's single order.

**Goal points and the changes that build them:**
- **G1:** C1 and C2 (C4 documents the order).
  After the diff, `writeSettledRow` (`accountrow.go:147`) is the only code that holds both locks. It holds the account file's lock and, through `decideRow` → `pickRow` → `judgeStoredAccounts`, takes the ledger's shared lock (`pickorder.go:351`), so its order is account file, then ledger.
  None of the other ledger holders takes the account file's lock: `recordLaunch` (`sessionledger.go:135`), `takeReservation` and `releaseReservation` (`accountreserve.go:169, 195`), `recordPick` (`pickorder.go:392`), and the two reserve callbacks once C1 and C2 apply.
- **G2:** C1 and C2.
  Under the ledger's lock, `admitAndReserve` was the only code that reached `readAccountFile`. The other `updateAccountFile` callbacks hold the account file's lock but never take the ledger's: `restoreRow` (`accountrow.go:174`), `DropAccount` (`accountkeeper.go:84`) and `SwitchAccount` (`accountswitch.go:107`). No package outside `claudeengine` names either lock file.
- **G3:** C3. Its two rows cover both reserve paths.

No change lacks a goal point, and no goal point lacks a change.

Findings: none.

Tool calls: none.
