---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/peer_linux.go#readPeer
    summary: The peer is held only by its SO_PEERCRED pid, read again through /proc after the first message, so a tented caller whose connecting process has exited and whose pid is reused is judged by another process's namespace and ancestry, and creel's model polls a pidfd against exactly this.
    fix: "In internal/farmlisten/peer_linux.go#readPeer, read SO_PEERPIDFD in the same raw.Control call as SO_PEERCRED, as internal/creelengine/peer_linux.go#readPeer does (ENOPROTOOPT leaves no pidfd; EINVAL or ESRCH means the peer was already reaped), and keep the pidfd in socketPeer. A reaped peer counts as tented with pid 0, so it places nowhere. Add a gone check that polls the pidfd for POLLIN or POLLHUP with a zero timeout, as creelengine's peerProcess.gone does. In internal/farmlisten/socket.go#serveClient, call readPeer once at the top, before the first message is read, and close the pidfd when serveClient returns. Pass the read peer to peerRefusal in place of conn. In peerRefusal, after the namespace judgement and again after h.opts.PeerWorktree returns, refuse a peer whose gone check answers true or fails, with a refusal such as \"the gate call's process exited before the listener read it; way forward: re-run the gate call\". A kernel that hands out no pidfd leaves the check as it is today. Sharing the code with creelengine is optional: its peerProcess is unexported, so sharing means a new internal package, and this fix does not require one."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farm.go#runFarmListen
    summary: The namespace judgement assumes the listener runs on the host (the new comment says so), but `lym gate farm listen` run directly refuses no tented start, unlike every other farm-listener start; a listener started in a tent would judge that tent's own peers untented.
    fix: "At the top of internal/gatecli/farm.go#runFarmListen, before the cwd is read, add `if err := hubgeom.RefuseHubDaemonFromSession(\"farm listener\", farmStartFromHost); err != nil { return output.Err(out, fmt.Sprintf(\"gate farm listen: %v\", err)) }`, and add the import github.com/Knatte18/loomyard/internal/hubgeom to farm.go. farmStartFromHost is a constant of package gatecli (farmssh.go:509), and pair.go:522 and farmssh.go:575 guard the same way. The background start in pair.go:570 runs from a parent that already passed this check. Unverified: whether any other process starts `lym gate farm listen` without passing this check first."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/socket.go#peerRefusal
    summary: The placement runs in serveClient before admit and ignores the connection's context, over tmux calls with no timeout (reedengine TmuxCmd.output), so a hung reed server stalls a tented call even after the caller leaves, and Run's deferred serving.Wait blocks shutdown on it.
    fix: "In internal/farmlisten/socket.go#peerRefusal, take the serveClient ctx. Run h.opts.PeerWorktree(peer.pid) in its own goroutine that sends its result on a buffered channel of size one, and select on that channel and ctx.Done(). When ctx ends first, return a refusal; serveClient's caller has left or the listener is stopping, so the refusal goes nowhere. The goroutine finishes on its own and is not added to the serving group. Pass ctx from serveClient's call site."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-farm.md:34
    summary: The file says each clause names what holds it, but in the new Tented gate calls section the second bullet names nothing, and the first names TestSocket_TentedPeer, which stubs PeerWorktree and so holds neither the placement through strandbroker.Placer nor the claim that no tent writes the records.
    fix: "In pattern/PATTERN-gate-farm.md, section Tented gate calls, first bullet: replace the sentence naming TestSocket_TentedPeer with one saying it holds the refusals given a placement, and that the placement through `strandbroker.Placer` and the records it reads are held by review alone. Second bullet: append \"Held by review alone.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/farmlisten/run.go#Options
    summary: The PeerWorktree doc says an error says why the process places nowhere with the way forward, but Placer.Worktree also returns primeLocation, hostReed, config and tmux errors that carry no way forward, so the cannot-be-placed refusal then names none.
    fix: "In internal/farmlisten/socket.go#peerRefusal, change the placement-error refusal to `fmt.Sprintf(\"the gate call runs inside a tent, and its worktree cannot be placed: %v; way forward: run the gate call from its strand's own pane, or outside the tent\", err)`. In internal/farmlisten/run.go#Options, change the PeerWorktree doc line to \"An error says why the process places nowhere.\" A strand broker Refusal then names two ways forward, its own and the listener's, and both are true."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/socket.go#peerRefusal
    summary: A placement that answers an empty worktree root (rootOfAnchor returns an empty anchor unchanged) cleans to a dot, so a lease naming an empty path or a dot passes the comparison.
    fix: "In internal/farmlisten/socket.go#peerRefusal, after own is returned with no error, refuse when own is \"\", using the same \"cannot be placed\" refusal and naming an empty worktree as the cause."
---

The diff does what the amended entry asks for.
A tented peer, judged by network namespace with an unreadable peer counted as tented as creel does, is placed through the new `strandbroker.Placer`.
It is refused when it places nowhere or names another worktree.
The run-command rendering is declined, and the weighing is recorded in farmlisten's doc and PATTERN-gate-farm.
No finding blocks.

### [MEDIUM] Peer held by pid alone, open to pid reuse

**Location:** `internal/farmlisten/peer_linux.go#readPeer`, used from `internal/farmlisten/socket.go#peerRefusal`

**Issue:** SO_PEERCRED records the connecting process at connect time, but the listener reads `/proc/<pid>/ns/net` and the ancestry only after the first message.
The caller controls that delay.
A tented process can connect from a short-lived child that hands the connection over and exits.
It can then advance the host's pid counter with its own forks until the pid lands on another process.
If that process is in the host namespace, the call is judged untented and goes unchecked.
If it runs in another strand's pane, the call is placed in that strand and may name that strand's worktree.
The decision record asks for the judgement "as creel judges".
Creel holds the peer by SO_PEERPIDFD, and its `resolve` polls `gone()` after every read so that "a pid reused since never stands for the peer" (`internal/creelengine/server.go`).
The copy in farmlisten drops both.
The severity is MEDIUM rather than BLOCKING because the lease worktree's only reader is the farm's queue report (`internal/farmserve/scheduler.go:373`).
A reaped peer whose pid is not reused already fails closed: the `/proc` read fails, so the peer counts as tented and places nowhere.
No descriptor-passing route was found that lets a tented process present an untented process's connection.

### [LOW] `gate farm listen` refuses no tented start

**Location:** `internal/gatecli/farm.go#runFarmListen`

**Issue:** The new wiring comment says the listener runs outside every tent, and the namespace comparison is only correct if it does.
`startFarmListener`, `runFarmPair` and the SSH start all call `hubgeom.RefuseHubDaemonFromSession`; the verb itself does not.
A listener run in a tent would count that tent's own peers as untented.

### [LOW] Placement unbounded inside serveClient

**Location:** `internal/farmlisten/socket.go#peerRefusal`

**Issue:** `Placer.Worktree` lists tmux panes, scans identity records, lists worktrees and reads origin records, with no context.
reedengine's tmux calls have no timeout.
The call runs before `admit`, so a drain does not count it, but `serving.Wait` in the accept loop still waits for it.

### [LOW] PATTERN-gate-farm's new clauses don't name what holds them

**Location:** `pattern/PATTERN-gate-farm.md:34`

**Issue:** The background states that each clause names what holds it.
The second bullet of the new section names nothing.
The first credits `TestSocket_TentedPeer` with the whole clause, but that test stubs `PeerWorktree`, so it holds only the refusals.

### [LOW] PeerWorktree's error contract overclaims a way forward

**Location:** `internal/farmlisten/run.go#Options`

**Issue:** Only `strandbroker.Place`'s refusals carry a way forward.
Errors from wiring reed, loading config or listing panes reach the caller as "its worktree cannot be placed: <err>" with none.

### [NIT] Empty placed worktree matches an empty lease worktree

**Location:** `internal/farmlisten/socket.go#peerRefusal`

**Issue:** `filepath.Clean("")` is `.`, so when the record's worktree is empty, a lease naming `""` or `.` passes.
The effect is harmless: such a lease names no real worktree.

## Rejected

- PATTERN.md:50 index line not updated (lens:code-affected-set, LOW): the entry's `Rule:` line is unchanged, and the decision asks only to record the weighing in the background file. Rewriting the index line would change the entry's rule text, which this round's directive does not declare.
- strandbroker doc.go opening paragraph (lens:code-affected-set, NIT): the opening paragraph is still true of the Handler. The Placement section, which this diff extends, names `Placer` and what it answers, so the package doc does describe it.

## Notes on the focus

- Worktree senders: the only lease senders are `farmchoice.go:273` and `:334`, which send `request.root` = `location.WorktreePath()`.
  `cardverify.go`, `cardfixer.go`, `redfirstcheckout.go` and `run.go:917` fill slot-holder records, not leases.
  Temp checkouts and plain worktrees are barred from the farm (`farmcore/placement.go`), and both lymcwd and `git worktree list` give symlink-resolved paths.
  A tented caller that sits in no pane of the prime's reed server is refused by design.
- The extraction into `gatherPlacement`, `ancestryOf`, `primeLocation` and `hubWorktrees` leaves the broker's behaviour unchanged.
- `TestSocket_TentedPeer` keeps every row it had.
  `Placer.Worktree`, the `runFarmListen` wiring, the nil-seam refusal and the unreadable-peer branch have no test.
  Under the rubric's test-economy rule that is no finding: a break would mislabel a queue entry or fail closed, and it guards nothing the rubric counts as critical.
- On sharing code with creel: the duplication is one `/proc` link helper and the SO_PEERCRED read, and F1's fix says when to share.
- The claim that no tent writes the identity records holds: PATTERN-strand-broker's tent check lists them among the guarded directories.
  The farm sandbox claim matches PATTERN-gate-farm's held clauses on farmserve's confinement.
