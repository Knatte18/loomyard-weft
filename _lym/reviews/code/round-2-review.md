---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "The fixer's narrower rule holds: only a clean-up with no run beside it takes its own time as the order's, so a busy root is not emptied over and over, and the rest of the order is carried out once the runs have ended."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: open
    answer: "Nothing of the ruling is built: decideServerStep, PeerRuns and keepRoots know no held disk files. The ruling's way through `lym peer join --farm-for none` also fails on an own-user machine, where that join stops the server itself."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: open
    answer: "No added entry settles this held finding, so it is carried, although the arbiter's ruling accepts the diff as it stands."
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
findings:
  - id: F1
    carries: F9
    severity: MEDIUM
    class: design
    location: lymnet/farmserve/rootkeeping.go:105
    summary: "Once the machine drops its farm role, its server is stopped with the peers' files still on disk, where they stay without limit; on an own-user machine the join that drops the role stops the server itself (internal/peercli/start.go:267)"
    fix: "The arbiter ruled: \"Build it for a machine that drops its farm role while its peer service runs, and accept the gap for `lym peer leave`.\" None of it is built. The ruling's premise, that `lym peer join --farm-for none` leaves the server running until it has emptied the disk root, is false in own-user mode: runJoin reaches keepAndStart (internal/peercli/start.go:265-271) through finishJoin and readyMachine, and with no farm role that calls units.Disable(ctx, netdirs.OwnFarmServerUnitName, true), which is `systemctl --user disable --now`. So build all of this. (1) rootkeeping.go, keepRoots: at each look with no run on disk, when writtenPolicy(s.opts) reads without error and its Peers is empty, call pruneRevokedPeers for the disk root even when cleanDue is false. Put one look in a method of its own that takes no timer, so a test can call it. (2) peerruns.go: add to PeerRuns a bool such as HoldsDisk, JSON `holds_disk,omitempty`, which statusRecord sets when s.roots.disk is not nil and its peerNames lists a name, or a directory named with setAsidePrefix lies in the root; count a failed listing as held. Have keepRoots signal keepPeerRuns, through a buffered channel on server that keepPeerRuns also selects on, after each look, so the record is written anew once the value changes; the existing comparison in keepPeerRuns skips an unchanged record. A test that builds a server with no roots or channel must still work: a nil channel is never ready in a select. (3) serverkeeper.go: add the fact to serverFacts, set it in gather only when live, and have decideServerStep take stepStop only when it is false. A record of an earlier build lacks the field and so reads as holding none. Correct the docs of decideServerStep and the Server steps and Disk root sections of doc.go. (4) internal/peercli/start.go, keepAndStart: in own-user mode with no farm role call Disable with stop false, as disableFarmServer in block.go does, and leave the stop to the peer service's keeper, whose StopOwnUserServer ends an active unit; keep stop true in any other mode. Change to match: its doc, the `start` help in cli.go, the lines on it in peercli/doc.go (the start and join paragraphs), the sentence in joinText (join.go:694), which then says that the farm server stops once its runs have ended and its disk root is empty, and the subtest at cli_test.go:608, which then wants a disable call with no `--now`. Unverified: that the changed subtest still fails once the disable is broken. (5) Accepted by the ruling: `lym peer leave` does not wait. Under Disk or RAM in docs/gate-farm.md, and in a note runLeave (block.go) adds when the record before the leave had the farm role, say that files on disk may stay, and name the step: before leaving, run `lym peer join --farm-for none` and wait until the farm server has stopped. (6) Tests: two rows in the table of serverkeeper_test.go, a server with no farm role that holds disk files is left and one that holds none is stopped; and a case that one look of keepRoots, right after a clean-up, removes the files of a peer once the policy covers none. Extend TestPruneRemovesThePeersThePolicyNoLongerCovers in ramroot_test.go for the last."
  - id: F2
    carries: F15
    severity: LOW
    class: decision
    location: lymnet/peerengine/windowssetup.go:118
    summary: "The board entry asks to update the setup scripts with the docs, and the diff changes none of them"
    fix: "Leave the scripts as they are and defer to the run's parent, who picks one of two: accept no change, or update the comments of the Windows script to name the disk root, with a rise of WindowsSetupRevision. The arbiter has ruled for the first: \"No change to the setup scripts.\" The code bears its premise out: the disk root lies below the install directory the script already makes, and openDiskRoot makes the root itself. The finding is carried only because it was held by the parent and no added entry of the decision record settles it."
---

The round is incremental.
I checked each fix of round 1 against the code, and looked for blocking faults in the hunks the fixes changed; there are none.
`lym gate test ./lymnet/farmserve` passes at `tier0`: 387 passed, 0 failed, 25 skipped.
I ran no higher tier.

### [MEDIUM] Dropping the farm role leaves the peers' files on disk

**Location:** lymnet/farmserve/rootkeeping.go:105

**Issue:** `decideServerStep` still returns `stepStop` for any idle server without a farm role, the status record says nothing of the disk root, and `keepRoots` prunes only when `cleanDue` holds, which is up to an hour later.
So the server is ended before it removes what the peers left, and nothing outside the server cleans the root.
The arbiter ruled that this is to be built.

The ruling's named step also fails today in own-user mode.
`lym peer join --farm-for none` itself runs `systemctl --user disable --now` on the farm server's unit, through `keepAndStart`.
The subtest at `internal/peercli/cli_test.go:608` asserts that call.
A keeper that waits for an empty root would never get the chance there, so the join has to disable the unit without stopping it, as `lym peer block` already does.

### [LOW] The setup scripts are unchanged

**Location:** lymnet/peerengine/windowssetup.go:118

**Issue:** The entry asks for the setup scripts to be updated with the docs, and the diff changes none.
The arbiter's ruling accepts that, and I found nothing in the code against it.
The finding stays open by the rule for a held finding that no added entry settles.

## Focus answers

- **Clean-up beside runs:** no defect found.
  `removeUnused` asks for the oldest grant again under `uses` before each removal, and a grant is among the scheduler's holders before `useDependencies` takes `uses`.
  A wheel used since the item's limit stays when its marker goes.
- **Marking a grant's dependencies:** every wanted dependency is marked, one reported missing included.
  `HeldFiles` refuses a name that leaves the cache, and the glob that could panic is gone.
- **Lock order and grant cost:** no lock is held across a walk or removal of a whole peer.
  The order is `uses` before the scheduler's lock, and no code takes them the other way.
- **What stays on disk:** run directories, dropped peers and an `empty` order given during a run are handled.
  The gap that is left is the first finding above.
- **A peer that cannot be listed:** the others are still trimmed and cleaned, and the peer's readable bytes are counted.
- **Storage choice:** a queued disk grant is released and queued again for the RAM root once disk is off.
  Each fallback is reported with a cause that fits.
- **Text against code:** the names, help texts and docs that round 1 listed now match the code.

## Rejected

- `removeUnused` holds `uses` while one item is removed, so a grant can wait for the removal of one whole tree store.
  That is bounded by one item, not by a peer's cache, and is not blocking.
