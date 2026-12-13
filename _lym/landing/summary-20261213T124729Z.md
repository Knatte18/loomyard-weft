# Refuse a tented farm lease that names another worktree

The farm listener's unix socket used to take a lease request's worktree as a free-text label.
A session confined to a tent could reach the socket and name any worktree of the hub.

The listener now reads the connecting process with SO_PEERCRED.
It counts the process as tented when it lives in another network namespace than the listener, or when that cannot be read.
A tented process's lease request must name the worktree its own strand belongs to.
The listener asks `Options.PeerWorktree`, which production fills with the new `strandbroker.Placer`.
The placer walks the process's ancestry to a pane of the hub's reed server
and takes the one strand identity record bound to that pane, as the strand broker places its callers.
Those records lie where no tent writes.
A tented process that places nowhere, or whose strand's worktree differs from the one it names, gets a lease refusal with the way forward.
An untented process is not checked: any process of the user outside every tent can already do whatever a lease does.

## Design decisions

- **Placement, not the peer's cwd.**
  The cwd `/proc/<pid>/cwd` gives is the process's own choice, and untented calls legitimately run with `-C`.
  The identity record bound to the pane is the one fact about the caller that the caller cannot write.
- **Run commands stay as the call sends them.**
  Rendering the run's commands in the listener from the hub's config was weighed and declined.
  It would bound nothing the farm's sandbox does not, since the call's own tree's tests run any code on the farm.
  The toolchain check stays the one check on a run request.
  `farmlisten`'s package doc and `pattern/PATTERN-gate-farm.md` record the weighing.
- **Shared placement code.** `strandbroker`'s pane, record and worktree gathering moves into `placer.go`.
  The broker's handler and the new `Placer` both use it, so the two place a process the same way.
- **No protocol change.** The socket messages are unchanged, so `farmwire.ProtocolVersion` stays.
  A refusal reaches the caller as the existing lease refusal.

## Tests

`TestSocket_TentedPeer` dials the socket from a process in a user and network namespace of its own.
It now keeps that process alive while the listener reads it, and runs two listeners with a stand-in placement.
New rows cover a lease of the peer's own worktree, which is answered, and a lease of another worktree, which is refused.
A third row covers a peer that places nowhere, also refused.
Each row checks whether the listener asked to place the peer's own pid.
The existing socket tests dial from the test's own process, which is untented, and pass with no placement set.

## Merge danger

**Door:** two-way
**Blast radius:** farm
