```yaml
lens: guard-reach
outcome: reported
```

Task: trace whether each guard, refusal and branch the 12 cards add can be reached, and whether each guarded site recurs unguarded.

**Findings**

1. **BLOCKING: card 5, not-joined exit of the peer service (D1, D15).**
   - The card says `RunPeerService` "ends with no error, which its unit does not restart". That is false.
   - The peer service unit has `Restart=always`, and only `RunningExit` is a final exit status.
   - A machine paired today has this unit enabled. After the upgrade and before its join, the service exits with `ErrNotJoined` and systemd starts it again, over and over, until its start limit. Card 4's restart through the unit may then be refused.
   - The mode must exit with a status the unit lists as final, and an already written unit must carry it.
   - Evidence: `lymnet/farmserve/units.go:88-89`, `:116`.

2. **BLOCKING: card 6, block or forget of the last farmed machine (D8).**
   - The card drops the farm half "and the farm server's unit with it". Card 5 says that stop ends the server's runs.
   - Card 6 also says "A run granted before a block finishes", as D8 requires. On an own-user farm both cannot hold.
   - In the same state `AdmitPeerBlocked` is unreachable. With the farm half dropped, `serving_off` is true and `Admit` answers that first. The blocked machine's next call then does not name the block, which is an acceptance criterion.
   - Evidence: `lymnet/farmcore#Admit` (`ServingOff` is the first case); card 6 Intent; card 5 "Starts".

3. **BLOCKING: card 8, the block check is missing where `Join` adds a found machine (D8).**
   - `LearnPeer` and `AdmitPeer` check blocks and the cap of 64. `Join` writes found machines named by a flag as entries, and the card gives it neither check.
   - A blocked machine that returns under a new name on the same node answers the ask round and can be named in `--farm-for`.
   - It then stands in the policy with its key. `Admit` compares blocked names only (card 6), so a farm-user machine takes its login and its lease although no link forms.
   - Evidence: card 8 "`Join` adds each as an entry with `Proven` false"; card 7 rules 1 and 5; `lymnet/peerengine#KeyLines`.

4. **MEDIUM: card 4 step 2 and card 8, "linked" name check on a record not yet joined (D15).**
   - On the first join of a machine paired today, `--farm-for septim` passes the pre-check, since the old approval's entry holds the name.
   - `Join` then drops every old entry and refuses the name after the yes: "A name that no entry holds is refused".
   - If the verb classes the name as linked, card 8 also does not carry it as found. Entries of an unjoined record must not count as linked.
   - Evidence: card 4 Intent, first and second bullets of `Join`, and step 2.

5. **MEDIUM: card 10, a send-only WSL machine never starts its peer service.**
   - The card lets such a machine join "with no farm user and records no mode". That is exactly the state in which `Start` sets `Exception`.
   - `runStart` skips `keepAndStart` while `Exception` is set. `readyMachine` shares that code, so the join records a role and starts nothing.
   - Card 10 replaces card 4's condition in the join, but never names this second site.
   - Evidence: `lymnet/peerengine#Start` (`result.Exception = request.WSL && !request.FarmUser && next.Mode == ""`); `internal/peercli/start.go`, `runStart`, `if !result.Exception`.

6. **MEDIUM: card 9, the bar on runs to a peer linked only over SSH.**
   - The card says such a run "stays barred as a peer with no destination". `ChoosePeer` makes an own-user peer live from `gate.farm.peers` alone and never reads its destination.
   - A farm-user peer on another tailnet still names a host in its word, since `ownOffer` fills it from its own tailnet address, so its destination is not empty either.
   - Placement then takes the peer as live. Card 12's cause "has no destination because it is linked over SSH alone" is not reached for either.
   - Evidence: `lymnet/farmcore#ChoosePeer` (`if entry.OwnUser` branch); `lymnet/peerservice#Discovery.ownOffer`, `#Discovery.hostAddress`.

7. **MEDIUM: card 7, rule 1 (and rule 3) with an empty node id.**
   - A block can hold no node id: one by bare name, or one of a peer linked over SSH. A sighting can lack one too: from a hidden source (card 10) or the socket (card 9).
   - The rule does not say that an empty id matches nothing. As written, one such block refuses every known peer that arrives through the port proxy.
   - Evidence: card 7 rule 1; card 6 "blocked by its name alone"; card 10 "An accepted connection never vouches".

8. **MEDIUM: card 5, the sender half recurs unguarded in `lym gate farm pair`.**
   - `runFarmPair` refuses with `peerCause` only while `cfg.Farm.SSH` is empty.
   - With `gate.farm.ssh` or `--ssh` set, a machine that has not joined or does not send passes and goes on to the farm login.
   - `PeerNotJoined` and `PeerNotSending` are therefore unreached there. Card 5 does not list `runFarmPair`.
   - Evidence: `internal/gatecli/pair.go:213-224`. `startFarmOverSSH` (`internal/gatecli/farmssh.go:439-441`) and `runFarmStart` (`:611-613`) go through `peerCause` instead.

9. **MEDIUM: card 6, `leave` refused on a machine that has not joined.**
   - `Leave` clears `Joined` before the units are stopped and disabled. When a disable fails, for example with no user bus, a second `leave` meets "has not joined" and cannot finish.
   - The units then stay enabled across a boot, against D1.
   - Evidence: card 6 `leave` bullet; `lymnet/farmserve` `ErrNoUserBus`, handled in `internal/peercli/start.go`, `keepAndStart`.

10. **LOW: card 7, `Sighting`'s "whether the key was proved" is never false.**
    - The exchange calls `LearnPeer` only "after the proofs", and card 8's unproven entries come from `Join`. The unproven input has no caller.
    - Rule 3's "entry not yet proven" branch is likewise unreachable until card 8 creates such entries.
    - Evidence: card 7 "The exchange"; card 8 `JoinRequest` paragraph.

11. **LOW: card 6, `runBlock` and `runForget` take no context.**
    - Both must disable the farm server's unit when the farm half drops, and `UserUnits.Disable` takes a `ctx`.
    - Evidence: the declaration heads on cards 5 and 6.

**Per guard**

Reachable:
- Card 2: the proof failure and the frame that does not open. The non-empty verdict is reachable from card 7.
- Card 3: a count below 1.
- Card 4: the strand and terminal refusals. The name check is reachable but misjudges an old record (finding 4).
- Card 5: `PeerNotJoined` and `PeerNotSending` at placement, `lym peer start` before a join, `runLink` with no send half, farm half off, and `AdmitPeerUncovered` on an open connection.
- Card 6: `--remove` or `forget` with no such entry, and `AdmitPeerBlocked` while another machine is still farmed.
- Card 7: `LearnPeer` rules 1, 2, 4, 5 and 6, plus `PeerNotFarming` and `PeerBlocksUs`.
- Card 8: two different keys, no key, and two answers under one name.
- Card 9: every `admit` refusal, `link … peer` without `Admitted`, no running service, and an unadmitted key on the socket.
- Card 10: `ErrStaleFeed`, an unparsable feed, the `lym` path check, and the first-join stop.
- Card 11: an untrusted stamp over the link.

Not reachable as written:
- `AdmitPeerBlocked` after the last farmed machine is blocked (finding 2).
- The no-destination bar for an own-user peer linked over SSH (finding 6).
- The sender causes in `runFarmPair` with a destination set (finding 8).
- The unproven sighting (finding 10).

**Tool calls**
1. `internal/peercli/start.go` and `internal/gatecli/pair.go:165-235`: my context held only their outlines.
2. A search for farm server starts, `Restart=` and `choosePeerFarm` callers: my context held no complete list.
3. `units.go:88-101`, `runPeerServiceMode`, the `peerCause` sites in `farmssh.go` and `ownUserSenders`: my context lacked the restart values and these bodies.
