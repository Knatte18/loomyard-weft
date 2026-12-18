---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording says `peer_service` reads `started` when the verb started one just now; `UnitStarts.PeerService` (`lymnet/farmserve/unitstarts.go`) spawns a service without checking the lock where no unit can be used or the unit is not loaded, so a service already running reads `started` there. D4 states that case instead of the proposed wording. The rest of the fix is applied as proposed."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

All changes are in `_lym/discussion/decision-record.md` unless noted.

- F1 (fixed): the second D1 criterion's no-meeting case is now a record holding a linked, mail-taking meeting for another machine only.
  The `TestCreelCLI` criterion uses the geometry and beams seams `newSlackBridge` fills over the rig's hubforge hub, so no hand-written `slackengine.Geometry` stands in.
  Its refused post case holds a linked, mail-taking meeting for a machine other than the addressed one.
  The reply half gains a refused twin: a reply to a message from a machine whose meeting is not linked, while the record holds a linked, mail-taking meeting for another machine.
  The unverified fact holds: `testmain.setTempEnv` points `XDG_CONFIG_HOME` and `XDG_STATE_HOME` at a temp directory, the rig already calls `hubgeom.CreelGeometry` on the hub, and `machinename.Name` falls back to the hostname.
  So `hubgeom.SlackGeometry` resolves under the test binary with no Slack token or setup.
  That the rows fail once the gate ignores the machine cannot be run before the code exists.
- F2 (fixed differently, see the frontmatter): D4's first step says what `lym peer join`'s `peer_service` field reads, including the case where it reads `started` beside a running service.
  It names `lym peer start` for `not started`, and that both verbs refuse inside a tent (`internal/peercli/join.go:30-33`, `internal/peercli/start.go:95-97`).
  A link shown not linked or not taking mail now leads to D2's steps.
  The claim that the first check clears a stale record is replaced: such a record passes both checks while the peer is off, and the third step finds the cause.
  The D4 review criterion matches.
- F3 (fixed): D1's Bound drops the lock-probe reason, states that the hour bound makes a liveness check needless, and accepts a `lym peer revoke` made while the peer service is down (`stillApproves` in `lymnet/peerservice/link.go`).
  The Open risks entry names the revoke case too.
- F4 (fixed): D2 words every `lym peer approve` as the operator's, at a terminal on the named machine.
  The no-meeting bullet adds `lym peer join <machine>` for a machine this one already approves.
  The not-linked bullet adds this machine's own peer service.
  The no-mail bullet names both machines, since the record holds one combined `mail` flag (`lymnet/peerservice/link.go:172-173`).
  The D2 criterion matches.
- Self-check fixes: D2 conditions the approval on `<machine>`, names how to restart a peer service, and says both verbs refuse in a tent.
  D4 extends the `started` caveat to an unloaded unit, says its fixed way forward lists D2's steps per state, and reads the other side's approval from `lym peer join`.
  The reply's refused case holds another machine's linked meeting.
  The D2 criterion's stray "and" is gone.
  The D4 criterion uses D4's tent condition.
  `_lym/discussion/support-log.md` gains a Round 2 entry that records the replaced Bound reason.

## Self-check

- fix-consistency, LOW, D4 criterion and D4 disagree on who runs the verbs in a tent: fixed.
- fix-consistency, LOW, D2 omits the tent refusal of `lym peer join` and `lym peer start` (merged with fix-way-forward LOW on the same text): fixed.
- fix-consistency, LOW, stray "and" in the D2 criterion: fixed.
- fix-consistency, LOW, the support log keeps round 1's lock-probe reason: fixed.
- fix-claims, MEDIUM, `started` also shows beside a running service when the unit is not loaded: fixed.
- fix-proposal, MEDIUM, the reply's refused twin passes a gate that ignores the machine: fixed.
- fix-proposal, LOW, D4's fixed way forward cannot pick a D2 step by state (merged with fix-way-forward LOW, `lym peer list` cannot tell D2's states apart): fixed.
- fix-proposal, LOW, the approval on `<machine>` can be one already taken: fixed.
- fix-way-forward, MEDIUM, no lym verb restarts a running peer service: fixed.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
