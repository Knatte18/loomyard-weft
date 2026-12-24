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
---

# Fixer report, round 1

## Changes

- **F1.** `peerservice.Hub.Runs` is replaced by `Hub.HoldRuns`.
  `drain` asks every hub for its hold as the drain begins, ends a hub's farm connections once its hold answers,
  and calls the resumes with the farm server's, after the connections ended.
  `farmlisten.HoldRuns` and its listener end are in the new `lymnet/farmlisten/hold.go`.
  The unverified fact: the gate call socket tells a hold from its usual first message,
  since `serveClient` reads one `SocketMessage` first and an older listener closes on any kind but a lease request.
  The hold takes that socket, with the new kind `farmwire.FrameRunHold`.
  An older listener is waited for by its record inside `HoldRuns`, so `RelayedRuns` and `sentRunsPoll` are gone.
  Red-checked: the restart subtest failed with "Run() did not have the hub hold its runs" with the hub's hold not asked,
  and `TestSocket/AHoldRefusesNewRunsAndAnswersOnceTheActiveOnesEnded` failed with "HoldRuns() returned while a run was active"
  with the active-run check removed.
  That subtest is new, beside the extended restart subtest, rather than an extension of the drain subtest.
- **F2.** `serverKeeper.act` lifts the failed release record once a live server runs that release or a newer one.
  Red-checked: `TestAFarmUsersServerFollowsTheReleaseItsOwnMachineHolds` (tier5) failed with
  "the lift of the record of the served release did not happen" with the lift disabled.
- **F3.** `DownReason` names what `lym peer list` holds and the installed `lym farm --probe`, with its own-user flags.
  The unverified fact: `RunMode` runs the probe in own-user mode only with `-own-user`, so the text names it.
  Red-checked: the `NoFarm` row failed with the text's last clause changed.
  The `-ahead-of-unit` wording added by the self-check came after that run and was not red-checked on its own;
  the row asserts it.
- **F4.** The stale bullet is gone from `pattern/PATTERN-sole-parsers.md`.
- **F5.** `pattern/PATTERN-leaf-packages.md` and `docs/overview.md` say "the listener's starts".

## Gate repair

The verify command failed at tier1 in `TestHubFacts_TheStandInAnswersAsTheReaderDoes`.
The F1 change removed `peerservice.Hub.Runs`, and `cmd/lym/hubfacts_integration_test.go` still named it in the list of fields its comparison ignores.
The list is a string, so no compile caught it, and the gates this round ran before verify did not include tier1 of `cmd/lym`.
It now names `HoldRuns`. No assertion is looser.

## Self-check

- fix-code-correctness, LOW, the hold's warning names a listener that ended under a hold as one that takes none: fixed.
- fix-code-consistency, LOW, three docs name only the older ways the failed record goes: fixed.
- fix-code-consistency, LOW, `docs/gate-farm.md` promises a refusal that an older listener does not give: fixed.
- fix-proposal, LOW, the probe without `-ahead-of-unit` can name a swap failure the unit-run server does not have: fixed.
- fix-proposal, LOW, a follow-up or queued lease after the connections end is refused as a lost connection: fixed,
  with no test of its own since only the refusal's wording changes.

## Gates

`lym gate test --guards` passed over the computed diff scope after the self-check fixes.
One comment in `lymnet/farmlisten/doc.go` was reworded after it, and `lym gate test ./lymnet/farmlisten` passed on the committed tree.
`lym gate test --tier tier1` on `lymnet/farmserve` and `lymnet/peerservice` passed on the committed tree.
The tier5 test above passed with the F2 fix in place.
After the gate repair, `lym gate test --tier tier1 ./cmd/lym` and `lym gate test --guards ./cmd/lym` passed.
The whole verify command was not run again by this session.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
