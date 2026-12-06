- LOW: the `Loosened-Check:` trailer on commit `7dbab9be9`.
  Its cause reads "the hub's one reconcile also tears down dirty, finalize and snapshot, so its mutation list holds those pairs' entries", which describes the hub's behaviour and is not a measurement.
  The trailer also names the top-level `TestReconcileOrigin_EndedRuns`, while the narrowed filter sits in a nested subtest.

No other inconsistencies found:
- Doc comments of the new third step, `logLinesSince`, `runHoldSetterHook` and `holdSetterBeforePushHooks` match their code.
- Nothing in `TestBoltReplayByEntry` still refers to the removed `logs` or the renamed subtest.
- The remaining `failedPushesOn` calls are on hubs shared by several rows.
- Both `requireEnded` row sets use the new struct.
- `docs/research/README.md` and the report's `outcome` agree.

Throwaway repositories created: none.

Tool calls made: none.
