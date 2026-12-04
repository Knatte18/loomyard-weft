---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F7 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F1, F3, F6** (one commit, shared files):
  - `landedWhilePreVerifying` in `internal/landingshed/finalize_preverify.go` reports a run a lock holder's batch landed during the pre-verify's gate.
    It sets `Finalize.preVerifyOvertaken`.
  - `runFixer` returns nil at once for such a run, so no fixer runs and no attempt is spent.
  - `preVerify` clears the field before `gateAndFix`, and returns `nil, true` when it is set after, keeping no pass.
    The loop's `mergeUnlocked` then finds the landed entry and the locked pass finishes through `landHeld`.
  - `Call` skips `gatherBatch` while a pre-verify pass stands, with a comment.
  - `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` gained two rows: a task head moved during the lock wait is gated again under the lock, and a failure of a run landed during the gate runs no fixer.
  - Red-check, both rows: with `runFixer`'s call disabled and `checkGate`'s head comparison loosened, the landed row failed (`Call() = "stuck"`, fixer session ran) and the moved-head row failed (`lock held at each verify = [false]; want [false true]`).
    Both were restored and `git diff` was empty.
- **F2**: `docs/overview.md`'s Finalize paragraph describes the pre-verify, the run that leads no batch and gates nothing under the lock, and the other runs' gate.
- **F4**: `internal/landingshed/doc.go` excepts a run whose pre-verify stands from leading a batch, and says a pre-verified run gates nothing in its merge-in.
- **F5**: `SlotsFlag`'s doc in `internal/farmwire/pairing.go` carries `SwappedFlag`'s sentence that the flag never changes in a later build.
- **Self-check follow-ups** (one commit):
  - `landedWhilePreVerifying` also runs in `judgeFixerChange` before its `keepOutOfBatches`, and clears the failed gate's landing failure record.
  - The landed row asserts that the landing failure record is gone.
    Red-check: with `clearFailure` removed, the row failed (`the landing failure record outlived a landing that no gate judges`).
    Restored, `git diff` empty.
  - Docs fixed: the `Call`, `landUnderLock`, `gateAndFix` and `runFixer` doc comments, the `finalize_preverify.go` header, `internal/landingshed/doc.go`, `internal/farmwire/doc.go` (frozen flags) and the overview's order of pre-verify and batch wait.

`lym gate test ./internal/landingshed ./internal/farmwire` passed under tier0 and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness, LOW: the overtaken path leaves the landing failure record. Fixed.
- fix-proposal, MEDIUM: same finding as above, merged. Fixed.
- fix-proposal, LOW: a run whose pre-verify stood can be outrun and then leads a batch it did not wait for. Fixed: `internal/landingshed/doc.go` states it.
- fix-affected-set, MEDIUM: `judgeFixerChange`'s `keepOutOfBatches` call site covered no landed run. Fixed. It has no test row of its own: it needs a passing gate over a fixer change past the caps.
- fix-affected-set, LOW: `Call`, `landUnderLock` and `finalize_preverify.go` docs stale. Fixed.
- fix-affected-set, LOW: `farmwire/doc.go` frozen-flag list lacks `SlotsFlag`. Fixed.
- fix-consistency, LOW: batch-wait statements in the docs. Fixed.
- fix-consistency, LOW: overview order of the pre-verify and the batch wait. Fixed.
- fix-consistency, LOW: `gateAndFix` and `runFixer` docs omit the nil return. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
