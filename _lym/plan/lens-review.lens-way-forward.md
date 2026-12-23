```yaml
lens: way-forward
outcome: reported
```

Task: way-forward lens review of the plan: can each refusal's, stop's or recovery's next step succeed?

**Findings**

1. **BLOCKING: card 5 (D1, D15), the peer service's stop before a join becomes a restart loop.**
   - Card 5 says `RunPeerService` "ends with no error, which its unit does not restart". The unit has `Restart=always`; only `RunningExit` is final (`lymnet/farmserve/units.go:84-93`).
   - On a machine paired today and upgraded, and on one after `leave` whose disable failed, systemd restarts the service at once. It then hits the start limit, and a join's `systemctl start` or `restart` can be refused while that limit stands.
   - No card lists `lymnet/farmserve#PeerServiceUnit` or a final exit status. A new unit text also does not help the unit an earlier build already wrote.
   - Fix: a not-joined service idles (closes links and listeners, waits for the record), or exits with a status the already installed unit treats as final (`RunningExit`).

2. **BLOCKING: cards 5, 6, 7 and 12 (D1), the named `lym peer join --farm-for <sender>` drops every other sender.**
   - `--farm-for` replaces its whole list (decision record D1; card 4). Card 5's `connection.admit` refusal, card 6's block and forget texts, card 7's `PeerNotFarming` cause and card 12's list causes all name the one machine alone.
   - An operator who follows the step on a farm with `--farm-for a` stops serving `a`.
   - The text it replaces joined the accepted hubs for this reason (`lymnet/farmserve#connection.admit`, `accepted := strings.Join(append(...))`).
   - Fix: on the farm, name the full list, covered peers plus the new one. From the sender, say that the list must also keep the machines `lym peer list` shows there.

3. **MEDIUM: card 6 (D1), a `leave` that fails halfway cannot be finished.**
   - `Leave` clears the record first, then stops and disables the units. If `UserUnits.Disable` fails, for example with `ErrNoUserBus` (`lymnet/farmserve#UserUnits.systemctl`), the units stay enabled.
   - A second `lym peer leave` is refused because the machine has not joined, and names `lym peer join`. The boot then brings the units back, against D1.
   - The same refusal leaves a machine paired today no way to disable its units and drop its key lines except to join.
   - Fix: `leave` on a not-joined machine still disables units and removes what is left.

4. **MEDIUM: cards 6 and 8 (D8), the step a block names can run while the block stands.**
   - After a plain `block`, card 6 prints `lym peer join --farm-for <machine>` as the step that serves the machine again.
   - Card 8's `Join` adds a found machine as an entry, and no text has it check `Blocked`. `AskRound` proves no key, so a blocked machine is found and re-added, farmed, and written to the policy while blocked. `Admit` then refuses it.
   - Fix: a block's text names `--remove` first, then the join. `Join` and the round refuse a blocked name, key or node id, naming `lym peer block <machine> --remove`.

5. **MEDIUM: cards 5, 8 and 10 (D4, D15), a WSL farm paired today cannot complete the named join.**
   - Its Windows setup record exists at an older revision, so card 10's stop on "no Windows setup record" does not fire, and there is no feed.
   - `ErrStaleFeed` means the round finds no one, and the join has dropped its old peers. `lym peer join --farm-for <sender>` is therefore refused as neither linked nor found.
   - The refusal names no script. `lym peer start`, which writes it, refuses before a join (card 5), and `lym peer list` only names the join again.
   - Fix: write the script and stop also when the setup record is below the feed's revision, or have the refusal name the join without that flag, then the script, then the flag.

6. **MEDIUM: cards 7 and 9, a peer linked over SSH alone is not barred as card 9 claims.**
   - Card 9 says a run toward it "stays barred as a peer with no destination". `ChoosePeer` makes an own-user entry that `gate.farm.peers` names live, whatever its destination (`lymnet/farmcore/peers.go`, `if entry.OwnUser` branch).
   - The farm there has no host for the sender: a word with a user and no host records none. `ownUserSenders` then builds a login to an empty destination (`lymnet/farmserve/modesownuser.go:165-172`).
   - The sender is told of no cause and no step. Card 9 lists neither `ChoosePeer` nor `ownUserSenders`.
   - Fix: a bar for a peer linked over SSH alone, and `ownUserSenders` skips an entry with no destination.

7. **MEDIUM: card 7, `PeerUnreachable` loses its way forward.**
   - Card 7 deletes `internal/gatecli#reapprovalSteps`, whose result is the whole way forward of the `PeerUnreachable` text in `internal/gatecli#peerCause`. It states new steps only for `PeerNotFarming`, `PeerBlocksUs` and `PeerNoneLinked`.
   - The bar stays reachable: a covered peer whose destination is missing or names another user.
   - Fix: the card states the cause and step for it.

8. **MEDIUM: cards 6 and 7, `forget` is named where it cannot free anything.**
   - The refusals for no free loopback port (`lymnet/peerengine#lowestFreePort`), for no subordinate id (`lymnet/farmserve/identity.go:139-141`) and for 64 peers lead to `lym peer forget`, or in card 6 to an unstated replacement of the revoke.
   - An online machine that is forgotten is learned again within a minute, so the slot, port or id is taken again.
   - Fix: name `lym peer block <machine>`, or `lym peer leave` on the machine that is no longer used. For ports and ids, a narrower `--farm-for` also works if uncovered peers hold none.

9. **MEDIUM: card 4 (D15), a join that fails after its record write is not repaired by running it again.**
   - Step 7 restarts a running service only when this run dropped approvals or the machine was not joined. If `readyMachine` fails first (linger, `Keep`, no user bus: `internal/peercli#keepAndStart`), the next join finds the machine joined and skips the restart.
   - `UnitStarts.PeerService` leaves a running service alone, so the old build's process keeps running and can link with no one.
   - Fix: decide the restart from a recorded fact, or always restart in a join.

10. **LOW: cards 7 and 9, the idle warning's new step is not stated.**
    - `lymnet/peerservice#loop.refresh` tells a machine with no `tailscale`, no address or a tag to run `lym peer offer … --ssh` and `approve`. Card 7 removes both verbs and `--ssh` arrives in card 9, where the Intent does not mention the text.
    - Fix: card 9 states that it names `lym peer join --ssh <destination>`.

11. **LOW: card 8, two machines that answer under one name get a step that cannot resolve it.**
    - The text sends the operator to `lym peer list` once links form. There one of them holds the name, and the other shows as a name held under another key, with `lym peer forget`, which only swaps them.
    - Fix: name the change of one machine's name on that machine.

12. **LOW: card 8, a name neither linked nor found is refused "naming both lists" with no next step.**
    - Fix: say to have that machine on with `lym peer join` run there, or to use `--ssh`, then run the join again.

13. **LOW: card 10, a stale feed is named with no next step.**
    - `lym peer list` "names the feed" but not how to restore it.
    - Fix: name `schtasks /run /tn "lym tailnet feed"` on the Windows host, else the script again.

14. **LOW: card 5, the `port` refusal for a hub with no pinned port names no next step.**
    - It says only that the link has not named the hub yet.
    - Fix: name `gate.farm.peers` on the sender, which must list this farm, and that the link carries it within a minute.

15. **LOW: cards 5 and 6, after `--remove` a machine linked over SSH is not learned anew.**
    - D8 says it comes back only by a join that names it. Card 6's text "the machine is learned anew", and the `Admit` refusal's "and then the join", need `lym peer join --ssh <destination>` for such a machine. Card 9 edits `BlockPeer` and `ForgetPeer` but not these texts.

**Refusals and their next steps**

| Refusal or stop | Next step | Progresses |
|---|---|---|
| join or admit under a strand, join with no terminal | outside shell, terminal | yes |
| name not linked (card 4) or not found (card 8) | list | no: 5, 12 |
| peer service outside its unit | `pkill`, then `lym peer start` | yes |
| `lym peer start` before a join | join | yes |
| service ends when not joined | join | no: 1 |
| farm half off, or peer not covered | `--farm-for <sender>` | only by dropping others: 2 |
| `PeerNotJoined`, `PeerNotSending` | join, `--send` | yes |
| `PeerUnreachable` | none stated | no: 7 |
| `PeerNotFarming` | `--farm-for` there | as 2 |
| `PeerBlocksUs`, `AdmitPeerBlocked` | `--remove`, then join | yes over the tailnet, over SSH see 15 |
| leave when not joined | join | no: 3 |
| block or forget with no such entry | list | yes |
| name held under another key | forget | yes, except 11 |
| 64 peers, no port, no id | forget | no: 8 |
| two release keys | `lym machine release trust` | yes |
| `--ssh` to a machine not joined, or with no `lym` | join or install there | yes |
| forced word `peer` with no service | `lym peer start` | yes |
| SSH login or host key refused | join again | yes |
| new WSL machine | script, then join | yes |
| stale feed | none | no: 13 |

**Tool calls**

- `lymnet/farmserve/units.go`, `unitstarts.go`, `peerservice.go`, `identity.go` and `dial.go`, in spans: my context held only outlines of the unit code and the exit paths.
- `internal/peercli/start.go` and `lymnet/farmserve/modesownuser.go`, in spans: my context lacked the body of `keepAndStart` and of `ownUserSenders`.
- `lymnet/farmserve/units.go:80-118` and `runPeerServiceMode`: the first call showed no `Restart=` value for the peer service unit.
