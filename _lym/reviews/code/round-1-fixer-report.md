---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Plan now ends in the create as proposed, and the branch for next past the last desktop is gone since the same return covers it. The proposed keeping of the run.created guard as it stood was not made: placeLocked released the placement lock between the create and the replan, so other placements could fill the new desktop and the guard then failed with a false message. It now plans over the created desktops under the same lock hold, and the guard is reset per attempt."
  - id: F3
    disposition: fixed-differently
    reason: "Instead of wrapping the error after each of the two queries, one predicate, worthRetrying, counts errScriptLockBusy as retryable. Apply and CreateDesktops take the same script lock and return the same error (runner.go runScript), and a busy lock means no script was loaded, so they retry too."
  - id: F4
    disposition: fixed-differently
    reason: "Door is one-way as proposed. The proposed prose says an older binary drops the new keys on its next write, which is false: internal/state/doc.go keeps every undeclared key of the replaced file, on main as well. The summary says the keys are kept and can go stale."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The integration test's placement child never places a window, since its PATH holds no desktop program. TestWindowWatch instead drives watchPlacedWindow with a built lym and a live window process, and asserts the one window-watch record under HubOwner, its argv and its parent."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "A prime that does not resolve cannot be built the proposed way: lymcwd.NamedWorktree builds a location for any name. The in-process test runs the verb on a directory that is no hub and asserts exit 0 and the logged refusal. TestWindowWatch covers the prime resolution, the flag wiring and the retile flow through the real verb. The one line in placeHandedWindow that hands watchPlacedWindow to WhenPlaced stays untested, because reaching it needs a stand-in KWin that completes a placement."
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed-differently
    reason: "The proposed scenario cannot happen: placeWindow awaits the window before it waits for the parent, so an attempt cannot give up on the parent and then fail for a missing window. The row instead fails the locked query with a busy script lock after the parent wait gave up, and asserts the retry pause is the only sleep after it."
  - id: F21
    disposition: fixed
---

## What changed

- F1: `Plan` creates a desktop after the last one when every desktop from the start on is full; `placeLocked` plans over created desktops under the same lock hold.
- F3: a busy script lock is retried.
- F4: the change description's door is one-way; it also states the new retry, full-desktop and watch behaviour. `lym loom validate-description` passes.
- F5: the config template drops the grid caps. The desktophook tests pass at tier 0 and tier 1.
- F6, F17, F18, F19, F20, F21: test rows.
- F9: the watch starts through a double fork (`watch-window --fork`).
- F10, F15: `RoleWindowWatch` is spared by `EndSubject` and listed in the runproc docs.
- F11: a regrid whose placement lock stays taken is retried.
- F12: the watch is told the desktop the window was placed on (`--desktop`) and rebuilds it when the entry no longer names the window.
- F7, F16: `TestWindowWatch` and `TestWatchWindowVerb_LogsAHubThatCannotBeRetiled`.
- F13, F14: package doc and file header.

Verification: lint-comments passes. The gate passes at tier 0 and tier 1 over `internal/kwinplace`, `internal/reedcli`, `internal/runproc`, `internal/desktophook` and `cmd/lym`; the tier 1 log shows `TestWindowWatch` passing, not skipped. Tiers 2 and 3 were not run.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `reedcli/doc.go` does not name the `--fork` intermediate: fixed.
- fix-consistency, LOW, `SpawnWatch` logs nothing when its intermediate ends: fixed.
- fix-consistency, LOW, the change description's retry design decision reads wider than the code: fixed.
- fix-proposal, MEDIUM, the change description says an older binary drops the new keys: fixed.
- fix-proposal, LOW, other placements can fill a created desktop before the replan: fixed.
- fix-affected-set, LOW, `place-window` starting the watch is untested: fixed in part. `TestWindowWatch` now drives `watchPlacedWindow`; the `WhenPlaced` assignment itself stays untested, as under F16.

## Disputed

None.

## Deferred

None.

## Rulings

None.
