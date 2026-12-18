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
    disposition: fixed-differently
    reason: "The proposed wording says SlackGeometry fails only when no per-user directory resolves, which internal/hubgeom/slackgeom.go disproves: CreelGeometry fails on a hub with no recorded shortname, and SlackGeometryOf fails on os.Executable and machinename.Name. The Constraint names those reads and every failure, and keeps the reviewer's conclusion that the geometry reads no token or setup file."
---

# Round 1 fixer-report — Discussion

## Changes

All changes are in `_lym/discussion/decision-record.md`, plus a Round 1 entry in `_lym/discussion/support-log.md`.

- **F1, fixed.** The fourth D1 criterion moves off the `creelfake` bridge.
  It is now one row in `TestCreelCLI`, tier 1, with a real `slackBridge`, no Slack token or setup, and a meeting-record seam on a record written with `peerservice.RecordMeeting`.
  The row asserts that the post is journaled with a meeting and refused without one, and that a reply is journaled.
  A Constraint now records `PATTERN-test-stand-ins`.
  - Unverified fact 1, whether the harness can bring in a reply: it can.
    `NewProgramClient(location, "SLACK")` calls `DeliverMachine` at `internal/creelcli/cli_test.go:2255-2259`, and `requireMachineCarrier` admits SLACK or PEER (`internal/creelengine/machinemail.go:86`).
    So the criterion keeps the reply half.
  - Unverified fact 2, whether the row fails for a wrong machine: with a meeting recorded only for the right machine, a wrong machine reads as no meeting.
    On a bridge with no Slack setup, that falls to the `SendReady` refusal, so the post assertion fails.
    The plan's test step red-checks this.
- **F2, fixed (accept choice).**
  - Open risks now states the stale record with its pins: the only writers are `link.go` 153-191 and 221-234, and neither `Discovery.Run` nor `RunPeerService` resets the record.
    It also states the consequence on a machine without Slack.
  - D1's Bound accepts it, with this reason: a liveness probe would need the peer service's lock.
    `filelock` has only taking functions, and a `TryAcquire` probe like the one in `unitstarts.go:122` would make a starting `RunPeerService` return `ErrRunning` (`lymnet/farmserve/peerservice.go:80-86`).
- **F3, fixed.**
  - D4 now says `lym peer list` gains each approved peer's `linked` and `mail` state through `peerservice.ReadMeetings`.
  - Scope In names `internal/peercli/list.go`.
  - A Constraint pins that `runList` today has `"link": "approved here"` and calls no meeting reader.
  - The D4 criterion is updated.
  - `lym peer join` was not chosen: `joinLacks` names approval and meeting presence only, not the linked state.
- **F4, fixed.**
  - D4 adds the receiving-side step, and its Rationale names both causes.
  - A Constraint pins `PeerMail.Deliver`'s error cases.
  - The D4 criterion is extended.
- **F5, fixed.** D2 now picks its link step by meeting state: no meeting or not approved, approved but not linked, linked without mail, or unreadable.
  The D2 criterion names the wording for each state.
- **F6, fixed.** Scope, D5 and the D5 criterion now name three more places:
  - the post verb's help in `internal/creelcli/cli.go`;
  - the `Options.Bridge` field comment in `internal/creelengine/server.go`;
  - the `bridge` field comment in `internal/creelengine/pool.go`.
- **F7, fixed differently.** The geometry Constraint names every read `SlackGeometry` makes and every failure, as the frontmatter reason says.

No test was added or changed, since the target is a decision record, so nothing was red-checked.

## Self-check

The four forks all returned a report.
After the forks, these changes were made: the D1 Bound acceptance, the four D2 cases, the D4 order and service check, the D5 help, the Scope bullet, and the criteria wording.

- fix-consistency, MEDIUM, D1 Bound says the relay posts with the button on but leaves out `lym approve`: fixed.
  The Bound now names a running relay, the button and `lym approve`, and otherwise the hold's way forward or D4's.
  This merges with fix-claims MEDIUM.
- fix-consistency, LOW, the Constraint says "rows" but the criterion has one row: fixed; the Constraint now says "row".
- fix-consistency, LOW, the D2 criterion missed the not-approving and unreadable cases, and the second D1 criterion was stale: fixed; both criteria now name them.
- fix-consistency, LOW, the Scope In bullet seemed to reach into the excluded peer service: fixed.
  The bullet now says the state is read through `peerservice.ReadMeetings` and the record is left as it is.
- fix-claims, MEDIUM, the relay-posts claim was overstated: fixed, merged with fix-consistency MEDIUM.
- fix-proposal, MEDIUM, and fix-way-forward, MEDIUM (merged): a stale record sent D4's way forward to the wrong machine.
  Fixed: D4 first checks this machine's peer service with `lym peer join <machine>` (whose `peer_service` field shows its state) and `lym peer start`.
  It also says a stale record clears only when the service meets that peer again.
- fix-proposal, LOW, the D5 help left out Slack setup: fixed; it now reads "with its slack button on and Slack set up".
- fix-way-forward, MEDIUM, the unreadable-record case named no way forward: fixed.
  It now names fixing what the error names and posting again.
- fix-way-forward, MEDIUM, the not-linked case was a check with no next step: fixed.
  It now names `lym peer approve <machine>` here when no approval is listed, and otherwise that machine on with `lym peer start` there.
- fix-way-forward, LOW, the linked-without-mail case sent the operator only to the other machine: fixed.
  It now says to update lym on whichever machine runs one without peer mail, worded as an instruction.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
