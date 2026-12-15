```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the cards add, I checked whether the next step it names can succeed from the state the refusal leaves.

**Findings**

1. **BLOCKING. Card 7 with card 9 (D4): a lifted server refusal never reaches the sender, so the named next step cannot take effect.**
   - Card 7 builds the queue report's `Refusal` inside `connection.queueReport`. `dialer.serveRuns` sends that report only when `sched.watch()` signals (`internal/farmserve/connection.go:101-116`), and `sched.watch()` fires only on scheduler changes.
   - A policy rewrite, such as `lym peer serve on`, `lym peer approve --hubs …` or `lym peer approve <peer>`, changes no scheduler state, so no new report goes out.
   - Card 9 makes `listenerLeaser.Farm` fail at once while the last report names a refusal, so the sender sends no lease request either.
   - The listener therefore keeps the stale refusal, and every run stays local until an unrelated scheduler change or a reconnect. The way forward each refusal names (`serve on`, `approve`) does not progress.
   - Card 10 changes the policy only by restarting the server through `farmRig.connect`. It never lifts a refusal in place, so it cannot catch this.
   - The fix needs one of two things: the server re-reads the policy and resends the report periodically or on a file change, or the sender still asks for a lease while a refusal is mirrored.

2. **MEDIUM. Card 7 (D4): the unaccepted-origin refusal names `lym peer approve <peer> --hubs <origin>`, which drops the peer's other hubs and slot cap.**
   - Card 1 says "a re-approval of a recorded peer without a token keeps its key and offer and replaces its hubs and slots", and `--slots` defaults to 1 (card 3).
   - Following the step accepts the refused hub but un-accepts every other hub of that peer and resets its cap to 1. Those hubs' runs are then refused with the same cause, so the next step trades one refusal for another.
   - The refusal should name the full `--hubs` list (accepted origins plus the new one) and the current `--slots`. Alternatively, approve could add to the accepted hubs and keep the slots when the flags are absent.

3. **MEDIUM. Card 6, rule 5 (D3): two approved entries matching `gate.farm.ssh` can loop.**
   - Rule 2 with `gate.farm.peers` unset gives `PeerSSHUnmatched`, whose way forward is to set `gate.farm.peers`.
   - With the key set, the ambiguous `gate.farm.ssh` "adds no peer", so no match exists. Rule 5 requires the chosen peer's destination to be "`gate.farm.ssh`'s match", so it returns `PeerNotPaired`, naming `lym gate farm pair --ssh <its destination>`.
   - That destination is the same `gate.farm.ssh`. After the pair it is still matched twice, so `PeerNotPaired` comes again and the chain never progresses.
   - Rule 5 should compare the chosen peer's destination with `gate.farm.ssh` by user, host and port (`ParseDestination`), not against "the match".

4. **MEDIUM. Card 9 with card 7: a hub whose prime has no origin remote reaches a dead end.**
   - `fabricengine.HubOriginURL` errors when the prime has no `origin` remote, or one with no URL (`internal/fabricengine/codebinding.go:51`). Card 9 does not say what `newFarmPairing` or `startFarmOverSSH` do on that error.
   - If an empty `Origin` travels, card 7's `checkServable` refuses the pairing naming "the two approvals … and `lym gate farm pair` from a lym of this build". Neither step adds an origin, so the refusal does not progress.
   - The sender should refuse first, naming the missing origin remote and how to add one.

5. **MEDIUM. Card 1 (D1): the port-range refusal names `lym peer revoke` of an unused peer, which frees nothing on a farm-user machine.**
   - Card 1's revoke "on a farm-user machine moves the peer's ports to `Revoked`", and ports stay distinct "across every peer and every revoked entry" until the peer setup script reruns.
   - That script is peer-ssh-entry-link's, and nothing in this part clears `Revoked`.
   - On a farm-user machine the named step cannot free a port. The refusal should name the setup script rerun there, or the plan should state that only that rerun frees revoked ports.

6. **MEDIUM. Cards 1 and 3 (D4): after `PolicyAwaitsSetup`, running the setup script alone leaves the policy file unwritten.**
   - The change sits in the D1 record alone, and the way forward is "a run of the peer setup script".
   - That script only makes the directory (D4; Shared Decisions). Card 1 has no step that writes the record's policy into the new directory afterward.
   - After the script runs, the server reads a missing policy, which "approves no peer", so the approval still refuses every lease.
   - The way forward should add re-running the verb after the script (for example `lym peer approve <peer>` again, or `lym peer serve on|off`). Alternatively, a verb or the server could write the policy whenever the directory exists and the file lags the record.

7. **LOW. Card 7 (D4): the unapproved-peer refusal names `lym peer approve <peer>` with no `--offer`.**
   - For a peer never approved, card 1's `Approve` refuses a first approval with no token.
   - The chain still progresses through that second refusal, but the first could name `lym peer offer` on the sender and `--offer`.

8. **LOW. Card 1 (D2): the refusal of a token whose release key differs does not name the steps that recover from it.**
   - It names "the release key both machines must trust" but not `lym machine release trust` on the differing machine, followed by a fresh `lym peer offer` from that machine. The old token still carries the old key, so re-approving with it is refused again.

9. **LOW. Card 1 (D2): the refusal of a token whose `Offer.Machine` differs from the named peer has no way forward.**
   - It should name approving under the token's machine name, or a fresh offer made for this machine. `PATTERN-refusal-way-forward` asks every refusal to name its way forward.

10. **LOW. Card 3: two refusals have no stated way forward.**
    - `--slots` below 1 has no way forward named.
    - `revoke <machine>` of a machine the record does not hold has no behaviour or way forward stated.

11. **LOW. Card 9: `PeerNotPaired` names `lym gate farm pair --ssh <destination>` for any peer, but that pair refuses a destination logging in as any user but `lymfarm`.**
    - `farmPairCmd` Long says it "refuses a destination that logs in as any other user" (`internal/gatecli/pair.go:90`).
    - An own-user peer's offer destination is the operator's user, so for such a peer the named step is refused. Own-user serving belongs to peer-own-user-runner, so the cause should say so instead of naming pair.

12. **LOW. Card 9: `PeerNoneApproved`'s cause speaks of "the farm `gate.farm.ssh` names", but rule 1 is also reached with `gate.farm.ssh` empty and `gate.farm.peers` set.**
    - The text then names an empty destination. It should name the hub's listed peers in that case.

Tool calls: none; everything I needed was already in my context (`connection.go:101-116`, `pair.go:90`, `codebinding.go:51`, and the cards).
