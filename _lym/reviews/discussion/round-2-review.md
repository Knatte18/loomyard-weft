---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:152
    summary: The D1 rows on the gate's machine never fail for a gate that ignores the machine it is handed, since their negative case, no such meeting, is met by an empty record, and the reply half has no refused twin.
    fix: "In `## Acceptance criteria`, change the fourth D1 bullet (line 152) so that its refused case writes, with `peerservice.RecordMeeting`, a linked and mail-taking meeting for a machine other than the addressed one, and the post to `<machine>::ly:orch` is then refused with the Slack readiness refusal. Add to the same row that a reply to a message delivered from a machine whose meeting is not linked is refused the same way, beside the reply that is journaled. In the second D1 bullet (line 150), word the case with no meeting for the machine as a record holding a linked, mail-taking meeting for another machine only. In the fourth bullet, say that the bridge's geometry and beams seams are the ones `newSlackBridge` fills over the rig's hubforge hub, so no hand-written `slackengine.Geometry` stands in for `hubgeom.SlackGeometry`. Unverified: that `hubgeom.SlackGeometry` over the rig's hub resolves its per-user directories under the test binary's `testmain.Main` without a Slack token or setup; this review did not read testmain. Unverified: that the changed rows still fail once the gate ignores the machine, which a fixer cannot run before the code exists."
  - id: F2
    carries: F3
    origin: lens:existing-paths
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:84
    summary: "D4's checks do not show or lead to what they are said to: `lym peer join` starts a service and reports started when no unit can be used, takes the peer service's lock when the unit is loaded but inactive, and refuses inside a tent; and when `lym peer list` shows the link not linked or not taking mail, D4 names no next step."
    fix: "In D4 (lines 83-88), replace the first step with: run `lym peer join <machine>`, whose `peer_service` field reads `running` when a service runs under its unit or holds its lock outside one, and `started` when it started one just now; a `not started` field means `lym peer start` here, run by the operator from a shell outside any tent. State that `lym peer join` and `lym peer start` refuse inside a tent (`internal/peercli/join.go:30-33`, `internal/peercli/start.go:95-97`), so a tented orch asks the operator to run them. After the `lym peer list` step, add: when it shows the link not linked or not taking mail, take the step D2 names for that meeting state. Drop the sentence at line 87 that the first check comes first because it clears a stale record: a restarted service rewrites the meeting only when it meets that peer again (`lymnet/peerservice/link.go:153-191`, `221-234`), so with the peer off both checks still pass and the third step, the receiving operator, finds the cause. Update the D4 review criterion to the same wording."
  - id: F3
    carries: F2
    origin: lens:bound-breaker
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:51
    summary: The reason D1's Bound gives for accepting a stale meeting record without limit is inexact, since a unit-run service reads as live from its unit state with no lock and D4's own first check takes the lock in one branch, and the Bound leaves out a peer revoked while the record is stale.
    fix: "In D1's Bound, replace the sentences at lines 51-53 with: no check of the peer service's liveness is added to the gate, because the acceptance above already bounds each post at its hour; the record is read as it stands. Add to the same paragraph and to the `## Open risks` entry: a `lym peer revoke` of the peer while this machine's peer service is down leaves the record linked too, since only a running service ends a link on a withdrawn approval (`stillApproves` in `lymnet/peerservice/link.go`), so the gate stays open to that machine until the service meets it again; this is accepted for the same reason, because no carrier delivers a letter over a link that does not run and the relay checks `lym approve` per message."
  - id: F4
    carries: F5
    origin: lens:bound-breaker
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:60
    summary: "D2's per-state steps name a step already taken or one the receiving orch is denied: `lym peer approve` with no meeting where both machines approved but this one runs no discovery or no peer service, `lym peer start` only there where this machine's own service stopped, an unnamed side to update for a link not taking mail, and `lym peer approve` worded as the orch's step though shellguard's peer-grant row denies it to every agent."
    fix: "In D2's list (lines 60-66): word every `lym peer approve` step as the operator's, run at a terminal on the named machine, as `joinApprovals` in `internal/peercli/join.go` words it. In the no-meeting bullet, name `lym peer approve` on the machine `lym peer list` lists no approval of, here or there, and, when this machine already approves it, `lym peer join <machine>`, which names whether this machine's peer service is started and whether it discovers or needs the token flow (`joinLacks`). In the bullet for a meeting not linked, add the start of this machine's own peer service, `lym peer join <machine>` and then `lym peer start` here when it reports `not started`, beside the start there. In the bullet for a meeting not taking mail, replace whichever machine with: update lym on both machines, and restart a peer service whose binary predates peer mail, since the record holds one combined `mail` flag (`lymnet/peerservice/link.go:172-173`). Update the D2 criterion's wording to match."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: D4 now names the receiving machine's step and both causes, and a Constraint pins `PeerMail.Deliver` returning an error for a daemon not reached or a shortname no live hub reads.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: Scope, D5 and the D5 review criterion now name the post verb's help and the field comments of `Options.Bridge` and `bridge`.
  - id: F7
    status: resolved
    answer: "The fixer's wording is right: `hubgeom.SlackGeometry` also fails on a hub with no recorded shortname and on a binary path or machine name that does not read, and the Constraint now names those failures."
---

### [MEDIUM] The D1 rows do not pin that the gate keys on the addressed machine

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** The row drives the real creelcli `slackBridge`: the rig already hands `r.bridge` into `creelengine.Options` (`internal/creelcli/cli_test.go:422-424`), and a meeting written by `peerservice.RecordMeeting` is the owner's own writer, so the meeting seam adds no stand-in.
The harness can carry both halves: a carrier program's client calls `DeliverMachine` from `osl::zz:orch` in an existing row (`cli_test.go:2251-2268`), which gives the reply an original whose sending machine is `osl`.
A row fails when the gate is handed a concrete wrong machine, since the record then holds no meeting for it and the temp hub has no Slack.
A gate that ignores the machine and opens on any linked, mail-taking meeting still passes every row, though: the refused case, "the same post with no such meeting", and line 150's "no meeting for the machine" are both met by an empty record, and the reply half has no refused case.
D1's Bound, "only for a machine the meeting record shows linked", goes unchecked.
The row's "geometry and beams seams point at a temp hub" also admits a hand-written `slackengine.Geometry` in place of `hubgeom.SlackGeometry`'s output.

### [MEDIUM] D4's checks do not show or lead to what they claim

**Location:** `_lym/discussion/decision-record.md:84`

**Issue:** `lym peer join` reports the peer service through `farmserve.UnitStarts.PeerService` (`internal/peercli/join.go:60-73`).
Where no unit can be used it spawns a service and reports `started`, whether or not one already ran.
Where the unit is loaded but inactive it takes `netdirs.PeerServiceLockName` with `filelock.TryAcquire` (`lymnet/farmserve/unitstarts.go:102-133`).
It refuses inside a tent with "have the orch run it" as its way forward (`join.go:30-33`).
`lym peer list` gains the `linked` and `mail` fields, but D4 names a next step only for "when it is" linked.
A link that dropped cleanly, which `dropLink` records as not linked (`lymnet/peerservice/link.go:220-234`), therefore ends at the check with no step, though D2 has one for each state.
Line 87's ordering claim does not hold: after a crash, restarting the service does not clear the stale record while the peer stays off, so the list check still passes.

### [LOW] D1's reason for not probing the peer service is inexact

**Location:** `_lym/discussion/decision-record.md:51`

**Issue:** The Bound states the stale record's bound, without limit, and accepts it with a sound reason: each post comes back at its hour and nothing is sent wrong.
The added claim that "a liveness probe of the peer service would need its lock" holds only for a service outside its unit.
`UnitStarts.PeerService` reads a unit-run service as running from `state.Active` without the lock (`lymnet/farmserve/unitstarts.go:107-114`).
D4's own first check reaches the `TryAcquire` that D1 rejects.
A `lym peer revoke` made while this machine's service is down also leaves the record linked, and the Bound does not name that case.

### [LOW] D2's per-state steps name taken or denied steps

**Location:** `_lym/discussion/decision-record.md:60`

**Issue:** With no meeting, both machines may already have approved each other: the token flow, a WSL distribution or a machine that runs no discovery or no peer service records no meeting (`internal/peercli/join.go:93-111`).
"`lym peer approve` on both machines" is then a step already taken.
With a meeting approved but not linked, this machine's own service may have stopped cleanly, and `dropLink` then records `linked: false` (`lymnet/peerservice/link.go:194-234`), yet the bullet names only a start there.
With a meeting linked but not taking mail, the record's one `mail` flag combines both sides (`link.go:172-173`), so "whichever machine" names no side the operator can identify.
Line 62 tells the posting orch to run `lym peer approve` here, but the shellguard peer-grant row refuses that verb to every run, the orch included (`internal/shellguard/rows.go:396-414`, `825-832`).
`PATTERN-refusal-way-forward` binds webster, shed and loom only, so this is no PATTERN violation, but it strands the orch on the step the Constraint at line 130 promises it.

## Rejected

- Walkthrough W5, that step 3 of D4 gives the sending orch no route to the receiving machine's operator: the hub's orch is the operator's own session, and the step asks the operator, who reaches the other machine's operator outside creel.

## Merged lens findings

- F1 holds interactions F-I4, bound-breaker F8 and walkthrough W1.
- F2 holds interactions F-I2, existing-paths F2, bound-breaker F2 and F3, and walkthrough W4 and W6.
- F3 holds interactions F-I1, bound-breaker F1 and the revoke case of existing-paths F1.
- F4 holds interactions F-I3, bound-breaker F4, F5 and F6, and walkthrough W2 and W3.

## Not raised this round

This round is incremental, so a new finding is raised only at `BLOCKING`.
Two lens findings that are true but not `BLOCKING` and carry no prior finding are recorded here and not in `findings:`.
Bound-breaker F7: the Constraint "a meeting is linked only when both sides approve" is inexact for the short window `link` records `Linked: held != nil` next to `Approves: false` (`lymnet/peerservice/link.go:157-160`), until the held link's approval check ends it.
Existing-paths F1's revoke case is carried inside F3 instead, since it bears on the same Bound.

## Focus verdicts

- Focus 1, the post and reply row: it drives the real `slackBridge` with no new stand-in, and the `TestCreelCLI` harness carries both halves. It fails for a wrong concrete machine but not for a gate that ignores the machine (F1).
- Focus 2, the stale meeting record: D1's Bound states the bound, without limit, and accepts it because each post returns at its hour. The gate relies on no lock probe, but the probe reasoning is inexact and D4's first check takes the lock in one branch (F3, F2).
- Focus 3, the way forward after `bridge-unsettled`: `lym peer list` shows the link once D4 lands, but `lym peer join` does not reliably show liveness. With Slack absent, the dropped-link case has no step past the check, while the held-link case with a failing `PeerMail.Deliver` reaches the receiving operator through step 3 (F2).
- Focus 4, the refusals with no usable link: in each of the three states the named step can be one already taken, and `lym peer approve` is offered to an orch that shellguard denies it to (F4).
