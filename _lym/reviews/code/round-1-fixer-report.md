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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The finding says the bar push is the one caller of AutonomyQuietly, but internal/orchroute/runpost.go:93 calls it too. The doc states a reason that holds for both callers instead of naming only a long-lived display loop."
---

## Changes

- **F1.** `runBarPush` watches the discover signal as well as the bar signal.
  A create, write or rename of it drops everything pushed; its removal by the discovery loop is ignored.
  `barRoster` numbers each entry, and a session whose number changed is dropped from the pushed state before the push.
  The unverified fact holds: `fswatch` delivers the stop marker's rename as one event, which costs one full push, and the removal after it is ignored.
- **F2.** Took the first option: a prime or beam session with no action row holds its anchor in `@lym_orch_dir` and `@lym_button_dir`.
  The orch directory is returned by every path after the button context is read, including an unresolvable shell and a failed beam lookup.
  The RC button is then drawn in such a session and its click runs from the anchor, the same directory a prime or beam session with buttons uses.
  The change description names this.
- **F3.** `barRoster.enter` wakes the push through a one-slot channel, which `snapshot` drains.
- **F4.** `TestAutonomyToggleWords_DrawsEachLevel` pins the word of each level.
- **F7.** The change description says only totals were taken and the split is inferred.
- **F8.** `watchedSession` keeps a re-read of the button place while the read fails; each non-idle discovery cycle retries it.
  The first failure logs at Warn.
- **F9.** The `orchDirOption` and `buttonDirOption` comments match the behaviour.
- **F10.** `AutonomyQuietly`'s doc rewritten.

Also changed, from the gate:

- `cmd/lym/tiersleep_test.go` allows `barpush_test.go`'s long sleeps, which run on a fake clock.
  The `Loosened-Check:` trailer is in its own follow-up commit.
- `cmd/lym/filelength_test.go` lowers the ratchet entry of `internal/fabriccli/fabric.go` to its current length.

`_lym/landing/summary.md` is edited and passes `lym loom validate-description`; it is not committed.

## Red checks

- `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal`:
  - without the discover-signal forget and the per-entry forget, the 23s and 24s rows differed in `knew` and `held`;
  - without the entry wake, the re-entry push came at 28s and the 30s push was missing;
  - with the removal waking the push, extra calls came at 24s and 25s in place of the 24.5s one.
- `TestAutonomyToggleWords_DrawsEachLevel`: with Full mapped to the halts word, the `Full` row failed.
- `TestPinButtonRowLocked`: without the directory fallback, `PrimeWithoutEntriesStillPinsItsDirectories` and
  `UnresolvableShellRendersNothingAndWarns` failed.

Gates: tier 0 green on `internal/reedcli`, `internal/reedengine` and `cmd/lym`, and on `internal/hubgeom` before the self-check edits.
Tier 1 green on `internal/reedcli` and `internal/reedengine`, and tier 2 green on `internal/reedcli`'s watchdog and
enter-session tests, both before the self-check edits, which changed only comments, docs and one tier 0 test.
F8's retry has no test of its own.

## Self-check

- fix-code-correctness, LOW (the test did not pin that a removal wakes nothing): fixed.
- fix-consistency, MEDIUM (change description still said only changed fields are set): fixed.
- fix-consistency, LOW ("when it changes" left in docs and comments): fixed.
- fix-consistency, LOW (`DiscoverSignalFileName` comment named one waker): fixed.
- fix-consistency, LOW (change description's testing bullet): fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
