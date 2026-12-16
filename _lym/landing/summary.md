# Judge a creel sender tented by its launch record, not its hub

`senderTented` in `internal/creelengine/tenting.go` judged every strand sender by its hub's tenting switch alone.
With tenting on, every strand of the hub counted as tented, the unconfined orch included.
Mail from such an orch to a strand of another hub was dropped as sent from a tent, though the orch had no seccomp filter and no `LYM_TENTED`.
The refusal's way forward asked to relaunch the receiving orch under tenter, which a prime start refuses.

This change fixes both halves.

## What changes

- A strand sender is tented when its own last launch was, read from the strand's launch record, as a program or EXTERNAL sender in a strand's pane already was.
  The switch no longer tents a sender, so a tenting hub's orch, started outside tenter, posts untented.
  A launch record that cannot be read still counts as tented.
- The strand identity records, which lie where no tent writes, now place an untented strand sender too, while the hub's tenting is on or cannot be read.
  Without this, a tented session could rename its own strand in reed's state and take the launch record of an untented one.
  `placementChecked` in `server.go` carries the rule.
- No orch starts under tenter, so the refusal names a route that works:
  - An inject into an orch of the sender's hub names a post to that orch.
    This now covers a command inject as well as a text inject.
    `refuseTentedInject` loses its `isText` parameter.
  - Mail across hubs or machines to an orch names a post to the orch of the sender's hub, which takes tented mail and carries the text on.
    When the sender is that orch, it names the orch's relaunch outside tenter.
  - Mail to any other strand still names the receiver's relaunch under tenter.
  `tentedReceiverWayForward` in `tenting.go` builds the wording for the cross-hub refusal, the posted-back notice and the cross-machine drop.

The doc comments in `internal/creelengine` and `internal/creelcli`, `pattern/PATTERN-agent-addressing.md` and the trial report's outcome in `docs/research` state the new rule.

## Design decisions

- The hub switch stays as the gate for placing senders by identity records, but no longer decides tenting.
  A strand's launch record is the one source for whether its session ran in a tent.
- The refusal for an orch receiver routes through the sender's hub orch rather than inventing a new verb, since creel already carries a tented sender's post, reply or forward to an orch of its own hub.

## Check by hand

- The cross-hub and cross-machine refusal wording against a live pair of hubs: tests cover it with fakes, and no real tented sender was run against a real orch.

## Merge danger

**Door:** two-way
**Blast radius:** creel
