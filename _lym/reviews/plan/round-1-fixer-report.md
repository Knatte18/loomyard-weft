---
dispositions:
  - id: F1
    disposition: ruling
    reason: "The parent chose (b): card 6 records and runs nothing on a probe printing another handshake version, runs the refuse step through `unlocked`, and gains a subtest."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Own `updater.swap` order: the proposed restore would leave no installed lym on a farm running no release, and a failed `store` writing in place would lose the stored release."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "`BuildDown` for a nil `Release` is set only when the builds differ, since setting it unconditionally marks every such hub down, the defect F8 names."
  - id: F9
    disposition: ruling
    reason: "The parent chose (a): card 6 stops with the ruled way forward when no binary runs the refuse mode, and keeps the blocked-write wording for a run that exits `farmExitFailure`."
  - id: F10
    disposition: fixed-differently
    reason: "A repin gives up only a pending update whose swap has not begun, and `receivePlugin` and `store` verify against the pin again, since `giveUp` during a swap removes the file under its probe and records the build refused."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Finishing the promotion and then going on as the branch does records the healthy promoted release as refused when the installed probe fails, so card 6 records nothing for an installed build the update record already names."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "Today's logic would still run a previous server that is no release, so its run loop also skips `lymfarm.previous`."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: ruling
    reason: "The parent accepted the split in the decision record; card 5 already states it, so the plan needs no change."
---

# Fixer report, plan review round 1

`lym loom validate-plan --overlay` passes on the final plan.
The round changed plan files only, so no test was run or red-checked.

## Changes

- **F1, F9, F13, F15** (card 6): the branch is rewritten around one refuse step under the server's lock.
  It covers the version-mismatch stop, the two stop wordings, finishing a cut-short promotion, and the previous-release guard.
  The header values gain `release_manifest`, and `TestStartScript` gains the version-mismatch subtest.
  The overview's record decision states the version-mismatch outcome.
- **F2** (card 4): the test joins the Edit list and gets a pin, a stored release and an `incomingRelease`.
  The unverified fact does not hold: `updaterIn` sets no `BuildID`, so the test builds the store anew with `newReleaseStore`.
- **F3** (card 4): `updater.swap` states its order and every exit, and `releaseStore.store` stages and renames.
  Own change in place of the reviewer's steps: the server's binary is renamed aside whether or not a release runs, and `store` removes it only after the write.
- **F4** (card 4): the first `TestUpdate` subtest keeps the previous binary.
- **F5** (cards 2 and 5): `joinHub` takes the release machine.
- **F6** (card 6): the rig copies the built `lym` into the install directory.
- **F7** (card 2): the `BuildDown` exemption is gone, and `report`'s return value is stated.
- **F8** (card 2): the empty `FarmBinary` and nil `Release` rules.
- **F10** (cards 1, 3 and 4, overview): the first-pin write under the lock, the lock's path, the repin's effect on a pending update, and the spool cleanup.
- **F11** (cards 4 and 6): `connection.requestLease` and `startFarmOverSSH` join the Edit lists.
- **F12** (card 1): `internal/farmwire/doc.go` moves to Edit.
- **F14** (cards 3 and 4): `take` returns the pin write's error, and the no-pin refusal names it.
- **F16** (cards 2 and 3, overview): both estimates, and the new tier0 sum.

## Self-check

- fix-consistency, MEDIUM, `connection` struct missing from card 3's Edit list: fixed.
- fix-consistency, MEDIUM, `TestUpdate`'s pending-update wait: fixed.
- fix-consistency, LOW, card 8's probe-fallback sentence lacks the version-mismatch outcome: fixed.
- fix-consistency, LOW, a machine failure read as "remove the stored release": fixed.
- fix-consistency, LOW, `store` renames onto the release directory: fixed.
- fix-claims, MEDIUM, the same rename: fixed.
- fix-claims, MEDIUM, `removeUpdateLeftovers` cannot remove a directory: fixed.
- fix-claims, LOW, `unlocked`'s status cannot tell a held lock from a failed write: fixed.
- fix-claims, LOW, card 2's `BuildDown` causes omit a machine holding an older release: fixed.
- fix-proposal, MEDIUM, two `joinHub` receivers replace each other's pairing: fixed, `joinHub` takes the hub name.
- fix-proposal, MEDIUM, nil `Release` marks a same-build farm down and reaches the pin check: fixed.
- fix-proposal, MEDIUM, the pending-update wait: fixed, merged with fix-consistency's.
- fix-affected-set, MEDIUM, the start-probe-failure and pending-update waits: fixed.
  The first also needed card 3's `restorePrevious` to keep the refused serial, which recording the build again would have dropped.
- fix-affected-set, LOW, `farmlisten/update.go`'s file comment on no card: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

- F1: option (b).
  Carried out in card 6 and the overview. Parent not messaged.
- F9: option (a), the ruled wording.
  Carried out in card 6.
  A cut-short promotion holds no stored release, so there the same wording names the previous-release record's directory.
  Parent not messaged.
- F17: option (a).
  No plan change, since card 5 already names `TestStartScript`'s subtest. Parent not messaged.
