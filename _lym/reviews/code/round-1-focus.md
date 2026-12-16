---
round: 1
focus:
  - "Root cause: in claudeengine, find every path that holds the hub's accounts.json.lock (updateAccountFile / updateCacheRecord on accountFilePath) and takes the ledger lock inside it (recordPick, judgeAccountsOver, sessionledger writers, machineusage, usage record writers). Settle whether the diff fixes the inversion that was seen, or only moves one read and leaves a path that still takes the two locks in opposite orders."
  - "In accountreserve.go and launchroom.go, check that no code run inside the updateCacheRecord(ledgerPath) callback takes the account file's lock. That covers admitAndReserve, judgeAccountsOver, noLoginRefusal, fitOrder and holdOrchReserve. Settle whether readAccountFile and readCacheRecord take a lock at all."
  - "The account file is now read before the ledger lock, where it used to be read inside it. Settle whether ReserveAccount and ReserveLaunchRoom can now act on a stale orchReserveAccounts result, and whether the earlier read order (toldCandidates, refreshStaleReadings, then the new read) keeps the behaviour the old single read had."
  - "Settle whether the new test in accountreserve_test.go fails on the inverted order, not just on a changed call count. Does it hold the account file's lock and check that the ledger's lock is free, or the reverse? Does it exercise both ReserveAccount and ReserveLaunchRoom? Does it still pass if the fix is reverted?"
  - "Check that the doc.go lock-order statement and the admitAndReserve comment match the code. The statement is that writers of the account file take the ledger's lock while holding the account file's, and that no ledger holder takes the account file's. Check this against the callers in accountkeeper.go, accountverbs.go, accountadmit.go, accountrenew.go and accountswitch.go. Check also that the comments follow the repository's comment conventions."
  - "Check the signature change to admitAndReserve (the new orchs parameter) against every caller and test. Check that the error wrapping and message prefix in the two new readAccountFile calls match the sibling code."
---

Seeded from the decision record, which has only a Goal section and no rulings, and from the diff
(4 files in internal/shuttleengine/claudeengine). The diff hoists the account-file read out of the
ledger-locked callback. The focus entries aim at the places a review is likely to miss: other paths
that invert the order, whether the test really fails on the inverted order, the stale-read
consequence of the hoist, and the doc and comment accuracy.
