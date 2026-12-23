---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The constant and the two-minute texts are as proposed. The proposed comment line and summary wording call these the longest steps and say the takeover's wait covers them, but a hand-over removes the pair through RemovePair (internal/pairteardown/handover.go:295), whose run-lock wait is bounded by runLockWait of two minutes (internal/pairteardown/loop.go:21). The comment drops the longest claim and names that wait, and the summary says the takeover's wait may not cover it."
  - id: F3
    disposition: fixed-differently
    reason: "The three texts are narrowed as proposed, with two changes. The summary says the lock sites include the named ones and adds acquireBoardWriteLock and the records write lock, since the proposed list was not complete. internal/runpusher/doc.go also keeps the pause gate waits, which the cancel ends."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

An earlier fixer session made and committed the changes for F1 to F9.
This session checked each against the tree after the parent merge, and all of them hold.

- F1: `settleParent` and `SettleRefused` return the context's error before recording a refusal, and both doc comments say so.
  A row in `TestSettleParent_LandingCases` covers a hand-over that a cancel ends.
  The earlier session red-checked it: with the check removed from `settleParent`, the row failed on the recorded refusal.
  The check in `SettleRefused` has no test.
- F2: `hostedHolderReleaseWait` is two minutes, with the comment, the package doc and the change description to match.
  How long the local git steps between the waits take is not measured, so the bound is no proven upper bound.
- F3: the pattern, the package doc and the change description name only the waits a cancel ends, and name the record-lock waits it does not.
- F4: `endHostedHolder` takes the judged holder's `since`, leaves a newer holder alone, and logs the did-not-end warning only for the judged one.
  Read in `lockAsHolder`: a holder record it cannot write is only logged, so the comparison would then read the older record and cancel the newer holder.
  No test covers the race.
- F5: the doc of `RunPassInProcess` and the change description say a cancel ends a running remote call of a pass.
- F6: the change description's `## Not run` names the file-length test.
- F7: the lock subtest cancels only after the wait has read its context.
  The earlier session red-checked it: with the `ctx.Done` case removed from `AcquireWriteContext`, the subtest failed on its one-minute deadline.
- F8: the named docs, and the sibling docs the self-check found, say the end of the context ends a running remote call.
- F9: the doc of `PusherDirName` says the takeover's file holds goroutine stacks.

This session made one further commit for the gate's budget finding on `internal/gitrepo`, which declared one test more than the merge base.

- `TestPushRound_ACancelledPushLeavesTheRoundToTheOthers` and its file `pushround_integration_test.go` are gone.
  Its case is the row `one push cancelled while queued` of the shared-round table in `TestPushAndFetch`,
  which asserts the cancelled push's error, the refs on origin, the tracking refs and the number of pushes origin received.
  Red-checked: with the round-lock wait ignoring the handle's context, the row failed waiting for the cancelled request to leave the queue.
  The `internal/gitrepo` tier 1 run then passed with no budget finding.

The change description's line that the cancelled push in a shared round extends an existing test now holds, and `lym loom validate-description` passes.
The earlier report left open whether the cancel ends the backoff between push attempts that the description lists.
It does: `SyncOptions.waitBackoff` in `internal/fabricengine/fabric.go` returns when the context ends.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## For the parent to know

A takeover's two-minute wait can run out while a hand-over waits on the removed pair's driver, which is bounded at two minutes on its own.
The change description says so, and the constant stays at the value the review asked for.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
