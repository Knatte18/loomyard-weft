---
dispositions:
  - id: F1
    disposition: ruling
    reason: "Parent decision #7560 keeps loom-resume and exempts it from the no-binding rule; carried out in cards 6 and 8 and the overview's relaunch-targets decision."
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
  - id: F13
    disposition: fixed
  - id: F14
    disposition: ruling
    reason: "Parent decisions #7561 and #7562 record both departures in the decision record; the plan needs no change, so nothing was edited."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Fixer-report, plan round 1

`lym loom validate-plan` answers `ok: true` after the last edit.
No test was added or changed, since the target is a plan, so the red-check rule has nothing to check.

## Changes

- Card 1 (F4, F16, F18): the restore, its Info log and its save live in `Engine.restoreRecordBindingsLocked` in `identity.go`, which `Resume` calls on one line.
  `Resume`'s launch loop moves out whole to `launchPlannedStrandsLocked` in the new `resumelaunch.go`, so `lifecycle.go` shrinks and the card lowers its `fileLengthRatchet` entry.
  The no-replacement claim is narrowed to the guarded paths, with the default-mode relaunch's kill stated as within the target session.
  `strand.go` edits are calls of a few lines.
- Card 2 (F9, F11, F18): `ReplayHeldStrand` becomes `ReplayStrand`, which relaunches a held or unbound strand and refuses only an unknown strand and one whose record binds a live pane.
  `reclaimDeadNameLocked` and `ReplaceStrand` join the Edit list and take the record's pane in the mode.
  The new reed helpers live in `identity.go`.
- Card 3 (F6, F15): the guard claim covers the ungated start, the account relaunch and a replay; for a gated kind it rests on card 8's pre-check.
  The off-Linux cause is dropped.
- Card 4 (F2): `serveBroker` uses `readPeer`, `refuseOtherArea` and `checkProgramClaim`, never `Delivery.Strands` or `resolveSender`.
  `BrokerPeer` carries the validated program claim in place of a `Sender`, and `Response.Sender` stays empty.
  `TestDaemon_Protocol` gains a row over a `Delivery` whose `Strands` fails.
- Card 5 (F7): `RunDeps` becomes `RunAndSync`, which runs the webster run and the fabric sync as `run` does.
- Card 6 (F1 ruling, F8, F9, F10, F12, F15, F20): `Request.All`, `Facts.Panes`, `Worktree.DriverGUID` and `RunRequest.Hub`.
  `Decide` admits `loom-resume` of the run's driver strand with a live matching binding, refuses `replay` and `account` of a live-bound strand, serves a run-wide `end` for an orch that parents the target, and serves an `end` of an unbound strand with an empty binding.
  `Place` keeps only records matching the pane id and live pid.
  `TestDecide` and the `Place` rows match.
- Card 7 (F8, F12, F20): `end` names `runproc.End` and the session kill for a run-wide end, and removes an unbound strand with no pane kill.
  `facts` keeps only this hub's runs, and fills `Program`, `Panes` and each worktree's driver GUID.
- Card 8 (F1 ruling, F3, F6, F7, F9, F13, F15): `loom-driver` and `loom-resume` arm through `c.arm`; `loom-driver` takes the bootstrap lock and reads the driver strand action; `loom-resume` runs `lym loom resume`'s own checks, then `resumeParkedDriver`, and replays nothing.
  `webster` calls `RunAndSync`.
  The two tests sit in `brokerrun_test.go` and `brokerrun_integration_test.go`.
  The Bound states that a gated kind's own runner keeps warn-and-go.
  `After` gains cards 5 and 6.
- Card 10 (F5, F17, F19): the tier0 test is dropped.
  `ensureCreelWhileTenting(prime)` lies in `dobbyprime.go` and reads the switch itself.
  `TestHubDobbyDeps_PrimeTickEnsuresRelay` gains the assertions, matching a new `creelcli.ErrDaemonNotSpawnedUnderTest` sentinel through `errors.Is`.
  `docs/overview.md` and creelcli's `doc.go` are extended.
- Overview: the relaunch-targets decision, the no-tenter decision, the dobby-test decision and the tier0 budget match the cards.

Fixed differently: F5's `fix` left open whether creelcli needs a sentinel; the card adds `ErrDaemonNotSpawnedUnderTest`, because `errors.Is` needs a type to match and a substring check is the alternative.
The disposition stays `fixed`, since the `fix` named the sentinel as the fallback.

## Self-check

Four forks returned reports, saved as `round-1-fixer-report.lens-fix-consistency.md`, `...lens-fix-claims.md`, `...lens-fix-proposal.md` and `...lens-fix-affected-set.md`.
No fork returned no report.

- fix-consistency, MEDIUM: card 8's garbled refusal clause; fixed, reworded for a strand with no identity record.
- fix-consistency, MEDIUM: `Facts.Panes` against `PaneBinding`; fixed, card 7 converts to `Pane`.
- fix-consistency, MEDIUM: `Program` string against bool; fixed, card 7 sets it true when the claim is non-empty.
- fix-consistency, LOW: items 4 to 9 and the `Create` convention for `resumelaunch.go`; no change, each agrees or the convention covers test files only.
- fix-consistency, MEDIUM: `reclaimDeadNameLocked` edited by cards 1 and 2; no change, the edits touch different lines and compose.
- fix-claims, MEDIUM: `Teardown.endOwned` does not exist; fixed, card 7 cites `Teardown.endOwnedProcesses`.
- fix-claims, MEDIUM: the no-tenter cause holds outside go test only; fixed, card 3 and the overview say so.
- fix-claims, LOW: `hubLogins` and `hold.go:117`; no change, `hubLogins` reads the switch as card 10 states, and the `spawn.go` half holds.
- fix-proposal, MEDIUM: `DriverGUID` had no source strandbroker can import; fixed, it comes from the reed directory through `loomengine.IsDriverStrand`, which card 7 uses.
- fix-proposal, LOW: a stale-pid record gets the wrong way forward; fixed, card 6's refusal covers a stale binding.
- fix-proposal, LOW: `recordHub` and `Response.Sender`; fixed, card 4 states both.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

- F1: the parent's decision #7560 keeps `loom-resume` and exempts it from the no-binding rule.
  Carried out: card 6's `Decide` admits a `loom-resume` whose target is the run's driver strand and whose record binds a live pane with the matching pid, and `TestDecide` gains its served and refused rows.
  Card 8 drops the replay and runs `lym loom resume`'s own checks before `resumeParkedDriver`.
  The overview's relaunch-targets decision is rewritten.
  The parent was not told, since nothing was left undone.
- F14: the parent's decisions #7561 and #7562 record both departures.
  The review says the plan needs no change, and the code the decisions cite matches the overview, so nothing was edited.
  The parent was not told.
