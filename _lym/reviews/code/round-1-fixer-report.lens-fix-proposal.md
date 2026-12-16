```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out. Findings:

**1. BLOCKING: an earlier-build farm is turned away before it can be updated**
- **Changed text:** `internal/farmlisten/accept.go`, `if h.opts.Peer != "" && farm.Peer != h.opts.Peer { h.turnAway(farm) … }`. This is the fixer's F1 listener admission.
- **Case:** a running farm server, or an installed release, from a build without `Hello.PeerName` sends `farm.Peer == ""`. Every listener with a chosen peer closes it before `hold`.
- **Why it cannot recover:** release offers and the lym push travel only over a held connection (`h.control` and `h.provision`), so the farm is never sent the newer release.
- A later SSH start does not help. A running server takes the new pairing and keeps sending no `peer_name`, and a farm holding a release starts that release again.
- **Result:** the farm stays down until it is stopped or repaired by hand. Status says only "no farm is connected".
- A farm with an empty `Peer` could be held for updating, since `listenerLeaser.Farm()` already refuses it runs.

**2. MEDIUM: F2's condition stops a second hub on a linked machine from being paired**
- **Changed text:** `pair.go`, `destination == "" && cfg.Farm.SSH == "" && len(cfg.Farm.Peers) == 0` with `chosen.Bar == farmcore.PeerNoneApproved`, and the matching `MachinePaired` in `farmssh.go`.
- **Case:** the machine approves its farm peer, and a new hub has neither `gate.farm.ssh` nor `gate.farm.peers`.
  - Before the fix, `pair` and the background join took the paired destination, which matched the peer, so it was chosen.
  - Now the bar is `PeerSSHUnmatched`: `pair` refuses with "matches 0 of the peers" and no join runs.
- The only path left, `PeerNoneApproved`, can never start a farm.
- `docs/gate-farm.md` still says "A second hub on the same machine needs no operator step" and that the second hub sets up with no step on the farm machine.
- The review's defect concerns only hubs that list peers, so `len(cfg.Farm.Peers) == 0` with a barred choice would have been enough.

**3. MEDIUM: F9's way forward names a step that cannot work**
- **Changed text:** `farmpeer.go#otherPeerLine`, "put the peer of %s first in gate.farm.peers".
- `ChoosePeer` already puts the single entry matching `gate.farm.ssh` (here the asked value) first, ahead of `gate.farm.peers`.
- So the two destinations differ only when the asked destination matches no approved peer (or only this machine's own entry). Then there is no "peer of X" to reorder.
- The step that works is approving the machine at that destination (`lym peer offer` and `lym peer approve`), or passing the chosen peer's destination.

**4. MEDIUM: F7 as proposed still lets a peer exceed a lowered cap**
- **Changed text:** `connection.go#answerLease`, `case share.slots < answer.Slots`.
- **Case:** the cap is 2, the peer holds one 1-slot lease, and a second 1-slot request waits because another peer holds the farm's other slot. The cap drops to 1.
- The scheduler grants the waiter under its old share (1+1 ≤ 2). `answerLease` sees `1 < 1` as false and sends the grant, so the peer holds 2 slots under a cap of 1.
- This contradicts `farmserve/doc.go`, "The peer's runs never hold more slots than its cap", and the new sentence there that a request queued before a lowered cap "is queued again under the new cap". That holds only for a request larger than the new cap.

**5. LOW: F8's sentinel wait is printed to the user**
- **Changed text:** `chooser.go`, `noSlotWait = 365 * 24 * time.Hour`.
- `localPickLine` (`farmchoice.go:447-450`) prints both the farm finish and the farm wait. A busy farm now reads "on the farm X in 8760h0m50s … after a wait of 8760h0m0s there", and the run record stores about 3.15e7 seconds.

Tool calls:
- `grep` of `localPickLine` in `internal/gatecli`: my context did not show the body of that function.
