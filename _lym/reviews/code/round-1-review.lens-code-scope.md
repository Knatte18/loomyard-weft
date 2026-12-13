```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions** (the Goal's points as the record's two parent entries amend them):
- **G1 / A1:** Check a lease's worktree for tented peers only, judged by network namespace as creel judges. Place the peer through strandbroker over the reed panes and identity records. Refuse a peer placed nowhere or one that names another worktree. Untented peers stay as today. farmlisten takes the placement through an Options seam.
- **G2 / A2:** Don't render tier commands in the listener. Record the weighing in farmlisten's doc and PATTERN-gate-farm, and keep the toolchain check as the one run-request check. This also settles the Goal's "weigh against the farm sandbox" point.

**Change → decision:**
- **C1** `internal/farmlisten/peer_linux.go` and `peer_other.go` add `readPeer` (SO_PEERCRED and the network-namespace comparison) → A1.
- **C2** `internal/farmlisten/socket.go` adds `peerRefusal` and calls it in `serveClient` before admit. It treats an unreadable peer as tented and a nil seam as refusing every tented call → A1. Creel's `senderTented` also counts an unreadable namespace as tented, so this matches "as creel judges".
- **C3** `internal/farmlisten/run.go` adds `Options.PeerWorktree` → A1 (the seam).
- **C4** `internal/gatecli/farm.go` wires `strandbroker.Placer{…}.Worktree` into `runFarmListen` → A1 (production placement).
- **C5** `internal/strandbroker/placer.go` adds `Placer` and moves `gatherPlacement`, `ancestryOf`, `primeLocation` and `hubWorktrees` out of `handler.go` and `handlerfacts.go` → A1. The new placer still calls `Place`, and sharing the gathering code is forced by having one placement for both the broker and the listener.
- **C6** `internal/strandbroker/doc.go` adds the Placer sentences → forced by C5.
- **C7** `internal/farmwire/runmessages.go` changes the `LeaseRequest.Worktree` doc → forced by A1, since the old text called it a mere label.
- **C8** `internal/farmlisten/doc.go`, socket paragraph → A1 (the old text said the worktree goes unchecked) and A2 (records the weighing).
- **C9** `pattern/PATTERN-gate-farm.md`, new "Tented gate calls" section → A2 (the requested record) and forced by A1.
- **C10** `internal/farmlisten/tentpeer_linux_test.go`: new rows for a placing and an unplaced listener, and a peer kept alive while it is read → forced by A1. The record does not ask for this test; it follows because A1 changes what `TestSocket_TentedPeer` pins.

**Decision → changes:**
- **G1 / A1:** C1, C2, C3, C4, C5, plus C6, C7, C8, C9 and C10 that A1 forces. Every element is built: tented only, network-namespace judgement, placement over the panes and identity records, refusal for no place or another worktree, untented unchanged, Options seam.
- **G2 / A2:** C8 and C9. The toolchain check in `serveClient` is unchanged, and no rendering is added.

**Findings:** none. Every change traces to A1 or A2, or is a doc or test edit a traced change forces. Each decision has changes that build it, and no change goes outside the amended entry.

Tool calls: none. Throwaway repositories created: none.
