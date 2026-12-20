---
dispositions:
  - id: F12
    disposition: fixed-differently
    reason: "The pre-verify is told apart by an explicit preVerifying flag, not by fz.lockHeld. lockHeld is false whenever no lock store is wired (landUnderLock sets it from fz.guard.lock.Store), which includes the locked-gate rows of TestFinalize_GateAndFixer such as \"the farm refused the call\", so the proposed split would drop their halt."
  - id: F5
    disposition: fixed
---

## Changes

- **F12** (commit `96c7a3dad`).
  `gateStop` no longer halts a pre-verify whose gate failed with no failed run: it clears the landing failure record, logs the gate's log path and marks the pre-verify dropped.
  `gateAndFix` then returns with no fixer, and `preVerify` keeps no pass, so the run waits for the lock.
  A run a batch landed during that gate still finishes its landing.
  The pre-verify's fields moved into `preVerifyState` in `finalize_preverify.go`, which keeps `finalize.go` within its file-length ratchet.
  The entry for `finalize.go` in `cmd/lym/filelength_test.go` is lowered from 1547 to 1546.
  `doc.go`, the doc comments and `_lym/landing/summary.md` state the exception.
- **F12 test.** The new row is in `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`, the test that already scripts a lock holder.
  It asserts a landing after one lock-free and one locked verify, and no fixer session.
  Red-checked: with `preVerifying` left false, the row ran and failed with a `stuck` outcome on the no-failed-run halt.
- **F12, self-check** (commit `6617ccec9`). `pattern/PATTERN-landing.md` states the exception.
- **F5.** `_lym/landing/summary.md` has a **Remaining solo landings.** bullet naming the three paths.
  It is a record file, so no commit of this round holds it.
  `lym loom validate-description` passes.

The last `lym gate test --guards` call passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `PATTERN-landing.md` missing the F12 exception: fixed as proposed.
- fix-code-consistency, MEDIUM, the solo-landing bullet read as a complete list: fixed as proposed, by dropping the count and calling the three the accepted exceptions.
- fix-proposal, MEDIUM, the same bullet: merged with the finding above, fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
