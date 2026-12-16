```yaml
lens: guard-reach
outcome: reported
```

I reviewed the plan through the guard-reach lens: for each guard a card adds, whether its state can occur, and whether the guarded site recurs unguarded.

**Findings**

1. **BLOCKING, card 7 (and card 8), D5 forward and "one connection per live peer".** A forward that was given up may never be tried again.
   - Card 7 stops a forward after its capped count, and the listener drains for it only once it holds no farm.
   - Card 8 adds further live peers whose connections are held but take no run.
   - Reachable sequence: the chosen farm-user machine sleeps longer than 20 sessions (waits double to `farmwire.RedialBackoffCeiling`, 30 s, `internal/farmwire/heartbeat.go:14`, so under ten minutes). Its forward is given up while an own-user peer stays connected.
   - "Holds no farm" then never comes true. `servesLinks` sees an unchanged config, so no replacement happens either.
   - The chosen peer stays unreachable for as long as the other peer, which takes no runs, is connected. `awaitFarmForward` fails every start.
   - Today the drain is the retry (`internal/farmlisten/forward.go`, `forwardAttempts`: "The listener then drains, so a later gate call starts one that tries again").
   - Change: keep retrying at the ceiling while any farm is held.

2. **MEDIUM, card 10, D5 "starts that hub's listener as a gate call would".** `RelayFarmLink` has no guard for a hub that is on and names the peer but is not paired yet (`gate.farm.listen` empty or no token).
   - This is reachable from the moment the operator sets the two keys. `hubs` then lists the hub, and the runner asks for it on every redial.
   - `ensureFarmListener` spawns `lym gate farm listen`. That exits on `ListenUnpaired` (`internal/gatecli/farm.go:349`), and the relay reports only "exited before it recorded itself; its output is in <log>" (`internal/gatecli/pair.go`, `awaitFarmListener`).
   - A gate call checks this first, through `farmcore#MayStartListener` with `ListenSet`.
   - Change: refuse naming `lym gate farm pair`, or leave such a hub out of `hubs`.

3. **MEDIUM, card 12, D5 outbound session.** The sender may be a farm-user serving machine, and no card guards or handles that.
   - On such a machine `lym peer offer` refuses any destination that does not log in as `lymfarm` (`internal/peercli/verbs.go`, `runOffer`, the `mode == ModeFarmUser` check).
   - So the runner's `Sender` destination is always `ssh://lymfarm@…`. Card 11 writes the relay's line into the operator's `authorized_keys`, not the farm user's.
   - The login reaches `lym farm entry`, which refuses `hubs` and names its own four words, or the key is refused. `linkFailure` then advises a fresh offer and approval, which gives the same destination again.

4. **MEDIUM, card 8 against card 10.** The chosen-peer rule admits an own-user peer that the relay always refuses.
   - `ChoosePeer` takes a peer whose destination matches `gate.farm.ssh` while `gate.farm.peers` is empty (`internal/farmcore/peers.go`, `matched`).
   - Card 10 refuses a hub that names the peer only by `gate.farm.ssh`.
   - This is reachable in the case D5 itself names: a farm-user machine runs `serve on --own-user` and makes a fresh offer with the same destination. `runOffer` checks the user only in farm-user mode.
   - The hub then has a chosen peer, `pair` says it connects by itself, and `runFarmStart` points at `lym machine start`, but `hubs` never lists the hub.
   - Change: do not count such a peer as live, or name `gate.farm.peers` in those lines.

5. **MEDIUM, card 6, repin mark.** The rule "removes the mark only once every one of them was sent it" guards `repinHeld` alone, and the same removal recurs unguarded.
   - `hub.repin` removes the mark as soon as one connecting farm's Hello names the asked key as pinned (`internal/farmlisten/update.go`, `if pinned == asked.PublicKey { h.removeRepinMark() }`). `hub.report` calls it at every connect.
   - With two peers, a farm that already pins the key and connects first clears the mark before the farm the operator asked to repin has connected.
   - `internal/farmlisten#hub.repin` and `#hub.report` are on no card.

6. **MEDIUM, card 2, the tier0 step for freed ports.** The freeing branch cannot be reached in the setup the card describes.
   - `Record.Setup` rises only when a change rewrites the script. `writeSetupScript` writes nothing without `Dirs.Lym` or without a port in `Record.SSH`.
   - `TestPolicyFileFollowsEveryChange` builds its directories with `machineDirs`, which sets no `Lym`, and never makes an offer for its own machine (`internal/peerengine/peerengine_test.go`). The card neither lists `machineDirs` nor says the row sets them.
   - The revision stays 0, so writing "the current revision" frees nothing.
   - The same gap hits `TestPeerVerbs`: `neve` never runs `offer --ssh`, so `setupNote` gives the no-destination text, not the script's path.

7. **LOW, card 2, `dropAppliedRevokes`.** A `Revoked` entry written by the earlier build has no `setup` and reads 0. If "none applied" is also held as 0, then "at or below" frees its ports before any script ran. The card must say that a missing applied file frees nothing, whatever the entry's value.

8. **LOW, card 3, exit 127 in `entryFailure`.** The card's reason is false in the ordinary case.
   - Before the peer setup script ran, the farm user's keys hold the operator's old key, not the peer key (`internal/gatecli/farmssh.go:298`). With `-i <peer key>` and `IdentitiesOnly=yes` the login is refused with exit 255, not given a shell.
   - Exit 127 needs an `IdentityFile` for that host in the operator's ssh config.
   - `sshRefusal`'s new text is therefore the line most operators see.

9. **LOW, card 4, `runFarmStart`.** The new first-line tent refusal makes two present guards unreachable, and the card does not remove them: the `repin` one (`internal/gatecli/farmssh.go:583`) and the "no live listener" one (`internal/gatecli/farmssh.go:632`). The comments at lines 577 and 628 become false.

10. **LOW, card 8, own-user refusal in `startFarmOverSSH`.** Its state cannot occur there.
    - `runFarmStart` refuses earlier.
    - `pair` with no `--ssh` goes through `pairWithDialingPeer`.
    - `pair` with `--ssh` has a non-empty `otherPeerLine`, since the chosen destination is empty, so it starts nothing.
    - In `runFarmStart` the own-user refusal must come before the `cfg.Farm.SSH == ""` refusal (`internal/gatecli/farmssh.go:624`), which would otherwise catch the case and advise `pair --ssh`. The card does not state that order.

11. **LOW, card 2, the script's "farm user is missing" refusal.** It is reachable only if the user is deleted after the script was rendered, since `writeSetupScript` writes nothing without the farm user.

**Guards traced**

| Card | Reachable | Not reachable, or a gap |
|---|---|---|
| 1 | policy refusal, unknown word, origin not accepted, pairing of another peer, `checkServable` | none |
| 2 | not root, held server lock, port range, both sides of the revision check in production | missing farm user (11), old entry at 0 (7), test setup (6) |
| 3 | `errFarmUnasked`, refused key, unreachable | exit 127 in the ordinary case (8) |
| 4 | tent refusal | the two guards behind it (9) |
| 6 | unlisted peer, second farm of one peer, lease with no held farm | repin mark (5) |
| 7 | port out of range, failed ask, claim held by another hub | drain after giving up (1) |
| 8 | listen refusal, own-user refusal in `runFarmStart`, both drain causes | refusal in `startFarmOverSSH` (10), choice against relay (4) |
| 9 | loopback candidate, name resolving to loopback | none |
| 10 | tent, missing variables, unapproved peer, other command, hub off or not naming the peer | unpaired hub (2) |
| 11 | line left after a failed revoke, mode change note | none |
| 12 | unlisted hub, no destination, other peer or hub in the pairing, error envelope, refused key | farm-user sender (3) |

**Tool calls**

- One grep over the `farmserve`, `gatecli` and `cmd/lym` tests, `RefuseHubDaemonInTent` and `RedialBackoffCeiling`: my context lacked which in-process servers dial loopback, the tent refusal's text and the ceiling's value.
