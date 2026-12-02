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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 1 fixer-report

F13 is a `decision`-class finding, so it went to the parent and is left out.

## Changes

One commit per group of findings that share a changed file.
Each commit is named below by its subject's finding ids.

- **F1** (commit with F2–F6, F8, F9, F11, F12): `serveHeld` in internal/farmserve/serve.go calls `proc.ReapInheritedChildren` on a swapped start, once it holds the lock and before the start probes.
  It logs the pids at Info and a returned error at Warn, and fails nothing.
  `Options.Swapped`'s doc names the reap.
  No import guard refused `internal/proc` in the farm packages.
- **F2**: `machine` holds `swapReleased`, a channel `holdProvisions` makes and `releaseProvisions` closes, instead of `swapHeld`.
  `enterProvision(ctx)` waits for it, and `provision` returns the restarting refusal and removes its staging directory when ctx ends first.
  `TestAnUpdateHoldsOffTheMachinesProvisions` covers a provision that waits out the hold and one whose ctx ends during it.
- **F3**: `swap` puts the new binary at `<InstallDir>/lymfarm` (`selfexec.FarmBinaryName`) and restarts as that path.
  It keeps the server's own binary as the previous one only when that is not the previous path already.
  The tier1 subtest `AServerStartedAsThePreviousBinaryPutsTheUpdateAtTheInstalledPathAndServesTheNextRun` covers it.
  `selfexec` is a leaf package, so `farmserve` may import it.
- **F4**: removed `forgetRefusedUpdate` and its two calls.
  Each refusal the record keeps now says the farm takes the build again only once the caller's build changes, through `refusedWayForward`:
  the chmod and machine-failure branches of `probe`, `restorePrevious`'s cause, and the handshake-version branch, which the self-check found missed.
  `doc.go` and the change description's Design decisions and Merge danger text say the same.
- **F5**: `TestAnUpdateThatArrivesBrokenIsGivenUp` has a row each for a chunk out of order, a SHA-256 mismatch and a binary past `maxUpdateBytes`.
  Each checks the file is removed, the hold is lifted and the caller end reads its connection as closed.
- **F6**: `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds`.
- **F7**: `SwappedFlagIsFrozen` in internal/farmwire/pairing_test.go, its own commit.
- **F8**: the first subtest of `TestAnUpdateHoldsOffTheMachinesProvisions` checks the hold's channel stays open until the provision in progress leaves, and the second pins the during-hold wait.
- **F9**: `TestACallerRefusedWithinTheBoundIsClosedWhenItEnds` injects `Now` and `After`, fires the bound's channel and checks the close.
- **F10**: `TestLeaseOfAFarmThatIsDownNamesItsCauseBeforeTheProtocol` in internal/farmlisten/relay_test.go, its own commit.
- **F11**: tier1 rows for a probe that prints another handshake version and one that exits 4.
  The other version derives from `farmwire.HandshakeVersion`.
- **F12**: `TestBeginRefusesWhileTheFarmDrains`, `TestRestorePreviousWithNoPreviousBinaryRestoresNothing`, a `ARequestNamingNoSHA256IsIgnored` subtest, and a `TestRun` subtest for the start's sweep of `.update-*` files.
  The listener's close after a failed send stays untested: no seam fails a send.
  The gatecli tests were not read for the `FarmBinary` wiring, which the finding left unverified.
- **F14**: one sentence in docs/overview.md, its own commit.

A gate finding then flagged two comments of the round: the doc of `refusedWayForward` ran to 120 characters, and the header of update_test.go wrapped mid-sentence.
Both are rewritten one sentence per line, in a further commit.

The change description at `_lym/landing/summary.md` is edited and passes `lym loom validate-description`; it is not committed.

### Red-checks

Each added test failed with the code it covers broken, through `lym gate test`, and the breaks were restored (`git diff` empty before the next commit):

- tier0: `TestACallerOfAnotherBuildIsGrantedNoRun/ARequestNamingNoSHA256IsIgnored` (request check removed; the run's nil-updater panic ended its binary, so the other tests were re-run on their own),
  `TestACallerRefusedWithinTheBoundIsClosedWhenItEnds` (`closeAt` removed), `TestASecondCaller…` (blocked list append removed), `TestBeginRefusesWhileTheFarmDrains` (drain check removed),
  `TestRestorePreviousWithNoPreviousBinaryRestoresNothing` (no-previous check removed), `TestDecodePairing/SwappedFlagIsFrozen` (flag renamed),
  `TestLeaseOfAFarmThatIsDownNamesItsCauseBeforeTheProtocol` (order reversed), `TestAnUpdateHoldsOffTheMachinesProvisions` (all three subtests; the wait and the idle close removed),
  `TestAnUpdateThatArrivesBrokenIsGivenUp` (all three rows; each check removed), `TestRun/AnUpdateFileAnEarlierServerLeftIsRemoved` (sweep removed).
- tier1: `TestUpdate/AnUpdateWhoseProbeRefuses/*` (both branches disabled) and `TestUpdate/AServerStartedAsThePreviousBinary…` (old swap restored) failed.
  The handshake-version row's reworded way forward was checked green afterwards, not red-checked again.

## Self-check

- fix-consistency, LOW: the change description's Merge danger text still named a start from the shortcut as lifting a refusal. Fixed.
- fix-code-correctness, MEDIUM: the handshake-version refusal's way forward named a step that no longer lifts a refusal. Fixed.
- fix-code-correctness, LOW: the handshake-version test row printed the literal `2`. Fixed, derived from `farmwire.HandshakeVersion`.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
