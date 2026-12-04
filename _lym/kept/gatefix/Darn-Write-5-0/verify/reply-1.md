Fixed: `TestFinalizeQueue_LandsABatch/ALeaderWhoseFixerChangePassedItsPreVerifyLandsAWaiterInOneBatchGate`.

The test asserted the leader's queue entry held outcome "landed", but a leader leaves the queue when it lands.
It now asserts the ledger holds a landing for the leader and that its queue entry is gone.
The waiter's "landed" outcome assertion is unchanged.
No assertion was removed: the check moved from the queue entry to the ledger and the entry's absence.

`lym gate test --gate darn-write` passes after the fix (tier1 and tier0, no failures).
Nothing left unfixed.
