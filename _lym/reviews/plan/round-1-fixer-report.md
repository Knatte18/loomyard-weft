---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The start choice is an exported type, farmserve.UnitStarts, with one method per process, not one function. The finding left unverified whether farmserve's probe seam needed a new field: card 8 had no probe field, only the function ProbeOwnUser, so UnitStarts holds Probe, SpawnOwnUser and SpawnPeerService, which only farmserve's own tests set. The four start functions are now unexported."
  - id: F2
    disposition: fixed-differently
    reason: "Recording the new destination's port whenever none is recorded would move the port of an upgraded machine, whose Record.SSH still holds the port sshd listens on. storeSetupDestination records that old port first, and card 11 refuses another --ssh port against SSHPort or, while none is recorded, against Record.SSH."
  - id: F3
    disposition: fixed-differently
    reason: "The outside-the-unit check and the ErrNoUserBus-only fall-through sit in farmserve.UnitStarts, which both verbs call, not in card 12's startOwnUserServer. The check applies to a loaded unit that is not active, so a machine with no unit starts as before."
  - id: F4
    disposition: fixed-differently
    reason: "The unit gains RestartPreventExitStatus as proposed. The proposed report of running outside the unit cannot come from the unit start, since systemctl start returns before the process exits RunningExit, so UnitStarts.PeerService tests the service lock before starting a loaded unit."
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

## What changed

All edits are to the plan under `_lym/plan`.
`lym loom validate-plan` answers ok, with one informational finding on the new testdata unit.
No code or test changed, so no test was red-checked.

- **F1:** card 8 creates `UnitStarts`, `StartOutcome` and the test of the start choice.
  Cards 10 and 12 call it, and their tier0 rows drive the real `farmserve` over `farmkit.Systemd` with no `farmserve` fake.
  Rows that need a probe or a spawn moved to card 8's test.
  Card 12 also drops the `farmServer` seam and `farmServerBound`.
  The overview's shared decision and tier0 budget, and each card's estimate, follow.
- **F2:** card 9 has `storeSetupDestination` record `SSHPort`; card 11 refuses another port and drops the port-moved note.
- **F3, F4:** card 8's `UnitStarts` rules and unit text; cards 10 and 12 report a process that serves outside its unit.
- **F5:** card 13 targets both package docs, and card 8 drops its `Uses:` heading.
  Card 13 also targets the other comments that say the setup script installs packages, and names the header of `pair.go`.
  Card 14 takes the same sentence in `farmserve`'s `doc.go`.
- **F6:** cards 4, 7 and 8 add their files to the lym-files background.
- **F7:** cards 4 and 8 name a test file for each tier.
- **F8:** card 4's tier0 test checks mode 0600, and the card rewords `setupScriptMode`'s comment.
- **F9:** card 4's `WriteRootSteps` refuses a missing `Dirs.Lym` or port.

## Self-check

- fix-consistency, MEDIUM, `Outside` read where no unit exists: fixed.
- fix-consistency, LOW, card 10 still used `Systemd.NoBus`: fixed.
- fix-proposal, MEDIUM, machine with no unit read as outside its unit: fixed, merged with the first line.
- fix-proposal, MEDIUM, upgraded record's port moved: fixed.
- fix-claims, MEDIUM, card 10 rows could spawn at tier0: fixed.
- fix-claims, LOW, `PeerService` read `Outside` on a machine with no systemd: fixed, merged with the first line.
- fix-claims, LOW, `OwnUserServer` did not say it returns an `ownUserServes` error: fixed.
- fix-claims, LOW, port could still move before `lym peer start`: fixed, merged with the port line.
- fix-affected-set, MEDIUM, card 10 rows could spawn at tier0: fixed, merged with the fix-claims line.
- fix-affected-set, LOW, stale setup-script texts outside every card: fixed.

## Disputed

## Deferred

## Rulings
