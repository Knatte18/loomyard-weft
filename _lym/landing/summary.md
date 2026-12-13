# Refuse a tented farm lease that names another worktree

The farm listener's unix socket took a lease request's worktree as a free-text label.
A session confined to a tent could reach the socket and name any worktree of the hub.

A tented process's lease request must now name the worktree its own strand belongs to.
A tented process that places in no strand, or whose strand's worktree differs from the one it names,
gets a lease refusal with the way forward.
An untented process's worktree stays unchecked: a process of the user outside every tent can already do whatever a lease does.

The listener reads the connecting process with SO_PEERCRED and holds it by its SO_PEERPIDFD.
It counts the process as tented when it lives in another network namespace than the listener, or when that cannot be read.
Where the kernel hands out a pidfd, a lease request of a process that has exited is refused, tented or not.
Off Linux no call is tented.

`lym gate farm listen` now also refuses to start inside a tent or from a session narrowed to its own pair,
since the listener's own network namespace is what it compares a caller's against.

## Design decisions

- **Placement, not the peer's cwd.**
  The cwd of the connecting process is its own choice.
  The listener asks `Options.PeerWorktree`, which production fills with the new `strandbroker.Placer`.
  The placer walks the process's ancestry to a pane of the hub's reed server
  and takes the one strand identity record bound to that pane.
  Those records lie where no tent writes.
- **Placement can be abandoned, but has no timeout.** It runs in its own goroutine,
  so a hung reed server does not hold a call whose connection has closed, or the listener's shutdown.
  A call that stays connected waits as long as the placement takes.
- **Run commands stay as the call sends them.**
  Rendering them in the listener from the hub's config was weighed and declined:
  the call's own tree's tests run any code on the farm, so the farm's sandbox is what bounds a run.
  The toolchain check stays the one check on a run request.
  `farmlisten`'s package doc and `pattern/PATTERN-gate-farm.md` record this.
- **Shared placement code.** `strandbroker`'s pane, record and worktree gathering moves into `placer.go`,
  used by both the broker's handler and `Placer`.
- **No protocol change.** `farmwire.ProtocolVersion` stays, and a refusal reaches the caller as a lease refusal.

`tmuxkit` also clears `LYM_AREA_NARROWED`, so a test's farm listener can start from a narrowed session.

## To check by hand

- **On a kernel with no SO_PEERPIDFD the peer is held by its pid alone, which is open to pid reuse**
  (`internal/farmlisten/peer_linux.go`, `readPeer`, and `internal/farmlisten/socket.go`, `peerRefusal`).
  There a caller could connect, exit and let its pid pass to an untented process or to another strand's process.
  Where the kernel hands out a pidfd, the exit is checked before the tent check and again after the placement.
  No test covers that exited-process refusal.
- **The production placement has no test.** `TestSocket_TentedPeer` stands in for `Options.PeerWorktree`.
  `strandbroker.Placer` and its wiring in `runFarmListen` were not run against a live tented call.
  Try a gate call from a tented strand in its own worktree, which should lease.
- **Other refusals with no test:** a listener with no placement, an unreadable peer, an empty placed worktree,
  a call that ends during placement, and a listener start inside a tent or a narrowed session.

## Merge danger

**Door:** two-way
**Blast radius:** farm
