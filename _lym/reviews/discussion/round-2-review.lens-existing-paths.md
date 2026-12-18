```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every existing path that writes, resets or reads the state each decision changes. The paths come first, then the findings.

**D1 / D3: the meeting record as the gate's input**
- `link` in `lymnet/peerservice/link.go:153-191` writes `Linked`/`Mail` when a link opens: **survives**.
- `serveLink` → `dropLink` in `link.go:194-234` records the meeting closed when a link ends: **survives**.
- A clean stop through ctx or `ErrInstalled`: `loop.stop` waits on `linkWork` (`discovery.go:379-387`), so `dropLink` runs before the service returns: **survives**.
- A crash, OOM kill or power loss leaves the record linked. The record states this in its Open risks and accepts it in D1's Bound: **survives as stated**.
- A revoke with `lym peer revoke` here wakes the links; `stillApproves` (`link.go:355-362`) ends the link and `dropLink` records it closed. With a live service: **survives**. With a dead service the record stays linked, and the gate reads only the meeting record, never `peerengine.ReadRecord`: **breaks** (F1).
- `link`'s branch with no approval on one side (`link.go:157-160`) records `Linked = held != nil`, so a meeting can show linked while `Approves` is false, until the held link ends at its next approval check: **survives**, since it is short-lived.
- The relay's handover `linkCarriedMachines` in `internal/slackengine/bridgeout.go:71-88` reads the same record and rule, and keeps its own answer when the record does not read: **survives**, consistent with D3.
- `lym peer join` reads the meetings (`internal/peercli/join.go:50`) for `Approves` alone: **survives**.
- `ReadMeetings` takes the record's own lock, not `PeerServiceLockName`, so a post does not disturb the service: **survives**.
- The read happens inside `replyAcrossMachinesLocked` while the store mutex is held. `SendReady` already reads files there: **survives**.
- `PeerMail.Outbound`/`Settle`/`Deliver` and the machine-hour return run on journaled entries, and the gate decides only at the post: **survives**.
- A creel daemon restart replays the pending machine-outbound entries, with no gate re-run: **survives**.

**D2: the refusals**
- `requireOrchSender` and `hasButton` stay on both routes, and `RelayPostReady` is unchanged: **survives**.

**D4: the held and returned way forward**
- The `button-off` hold the relay reports (`bridgeout.go:246-248`) and `MachineUnsettled` from `returnDueMachineLocked`, worded by `machineHoldWayForward`: **survives**, wording only.
- D4's named check `lym peer join` runs through `farmserve.UnitStarts.PeerService` (`join.go:61-73`, `unitstarts.go:102-133`): **breaks** (F2).
- The `lym peer list` `"link": "approved here"` field is asserted by substring in `internal/peercli/cli_test.go:284-314`. D4 adds fields beside it: **survives** if the field is kept.

**D5**
- Wording only: no paths to trace.

Findings:

- **F1. LOW, design, `_lym/discussion/decision-record.md` D1 Bound and Rationale.**
  - Summary: after this machine's peer service died with a link recorded, a `lym peer revoke` of that peer leaves the gate open to it without limit. The gate reads only the meeting record, which only a running service rewrites, so D1's premise that "the link is the operator's consent on both machines" fails once that consent is withdrawn. The record's stale-link risk covers a dead service, never a revoked approval.
  - Evidence: `lymnet/peerservice/link.go:355-362` (`stillApproves`, which runs only in a live service) and `link.go:220-234` (`dropLink`); `internal/slackengine/bridgeout.go:83` (the shared rule `Linked &amp;&amp; Mail`, with no approval read).
  - Fix: state in D1's Bound and Open risks that a revoke does not close the gate while the record is stale, and accept it with D1's reason (the message comes back at its hour). Alternatively, D3's reader also requires the machine in `peerengine.ReadRecord`'s `Peers`.
- **F2. MEDIUM, design, `_lym/discussion/decision-record.md` D4.**
  - Summary: the check D4 names first, `lym peer join &lt;machine&gt;`, is no read-only liveness check, on three counts:
    - In the branch where the unit is loaded but inactive it runs `filelock.TryAcquire` on `PeerServiceLockName`, the lock probe D1 rejects as disturbing a starting service.
    - Where no unit can be used it spawns a peer service and reports `started` whether or not one already ran, so its output does not show whether the service runs.
    - It refuses inside a tent, and its refusal's way forward, "have the orch run it", sends a tented orch back to itself.
  - Evidence: `internal/peercli/join.go:30-33` and `61-73`; `lymnet/farmserve/unitstarts.go:102-133` (the `!usable` branch spawns; `TryAcquire` at line 122); D1 Bound's lock-probe sentence.
  - Fix: D4 names a check whose output shows the running state, for example `lym peer join`'s `peer_service` field `running`, and states the branch that cannot tell. The record also reconciles D1's lock-probe rationale with the lock that check takes, and names the step for a sender inside a tent.

Tool calls:
1. Grep of the `RecordMeeting` callers, `linkWork` and `loop.stop`, plus the readers of the `approved here` field: my context lacked the meeting record's other writers, the clean-stop wait and the list field's consumers.
2. Read of `lymnet/peerservice/link.go:330-425`: my context lacked how a revoke ends a link (`stillApproves`) and `ownLinkFrame`'s `Mail`.

I created no throwaway repository.
