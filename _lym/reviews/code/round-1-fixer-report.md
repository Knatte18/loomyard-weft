---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

F2 is `decision`-class and went to the parent, so this report leaves it out.

## Changes

- F1: `farmwire.TestToolchainsFlag` is declared in `internal/farmwire/pairing.go` beside `SlotsFlag`.
  `cmd/lymfarm/main.go` registers it through `strings.TrimPrefix`.
  `farmToolchainsFlag` is deleted, and both gatecli `startServer` calls use the farmwire constant.
  The file header names the test flag, and the comment is wrapped for the line limit.
  Commits: `8b74e6197`, `e4998f8a3`, `d09c0f6e7`.
- F3: `TestRun/AStoredPairingThatCannotBeDecodedLeavesTheOthersServed` takes `FarmToolchainLiveLockName` exclusive while `Run` serves and expects ok false.
  After `Run` returns it expects ok true.
  Red-check: `holdToolchainParent` released the shared lock at once, and the gate showed the row fail at `serve_test.go:422` with `ok true`.
  The code is restored and `git diff` was empty.
  Commit: `6326de395`.
- F4: the new `TestStoreToolchainWaitsForAnotherServersKeepOnTheSameParent` holds the store lock, starts `storeToolchain`, waits for the unpacked program, and asserts that the call stays blocked and the version stays absent.
  After release it asserts the version is kept.
  It is a new test, not a row, because it needs a goroutine and a held lock that no table row shares.
  The wait on the unpack also ends the test at once if `storeToolchain` returns.
  A short fixed grace then shows the call still waits, since the lock gives no signal to wait on.
  Red-check: with the store lock removed, the gate showed the test fail at `toolchainstore_test.go:110` with "returned <nil> while another server held the store lock".
  The code is restored and `git diff` was empty.
  Commits: `9ce640701`, `fbe52ad53`.

## Self-check

- fix-code-correctness, LOW, F4 test failed with the defect only by its 10-second deadline: fixed, by selecting on `done` inside the poll loop; the goroutine's `t.Fatal` risk went too, since the stream is built before the goroutine.
- fix-proposal, LOW, `TestToolchainsFlag` sat in a file header that frames its constants as what builds rely on: fixed, the header names the test flag.
- fix-proposal, LOW, the F4 test's fixed 200 ms grace: not fixed. The pass path is deterministic and the lock offers no signal to wait on, so the grace is the only way to assert a call still waits.
  Disputed as `every fix worse` is not claimed, because the grace stays by design; the entry is recorded here only.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
