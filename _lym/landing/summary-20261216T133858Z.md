# Judge a creel sender tented by its process, not its hub

`senderTented` in `internal/creelengine/tenting.go` judged a strand sender by its hub's tenting switch alone.
Every strand of a tenting hub counted as tented, the unconfined orch included.
Mail from an orch with no seccomp filter and no `LYM_TENTED` was dropped as sent from a tent.
The refusal's way forward asked to relaunch the receiving orch under tenter, which a prime start refuses.

Now a strand sender is judged by the launch record of its own session, as a program or EXTERNAL sender in a strand's pane already was.
A hub's orch, started outside tenter, posts untented while the hub's tenting is on.
A launch record that cannot be read still counts as tented.

Closes the finding from the lyt trial in `docs/research/area-trial-lyt-steps-4-7.md`.

## Design decisions

- The hub's tenting switch no longer tents any sender.
  It still decides whether the identity records place a sender, since a tented session can rewrite its worktree's reed state.
  `placementChecked` in `server.go` now checks an untented strand sender against the records while the switch is on or cannot be read.
  A tented session that renames its own strand in reed's state to take an untented strand's launch record is caught there.
- No orch starts under tenter, so relaunching one under tenter is no way forward.
  The refusal of an inject into an orch of the sender's hub now names a post to it as mail,
  for a command inject as well as a text inject; `refuseTentedInject` drops its `isText` parameter.
- Across hubs and machines, the refusal of a tented sender's mail to an orch names a post to the orch of the sender's hub, which takes tented mail, and asks it to carry the text on.
  When the sender is that orch, the refusal names its relaunch outside tenter.
  Mail to any other untented strand still names the receiver's relaunch under tenter.
  `tentedReceiverWayForward` in `tenting.go` words this for both the cross-hub notice and the machine-inbound drop.
- `pattern/PATTERN-agent-addressing.md`, the `creelengine` and `creelcli` package docs, and the research index carry the new rule.

## Check by hand

- Run the `internal/creelengine` tests: `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail` and `TestStore_TentedMachineMail`.
  Their results are not part of this description.
- On a tenting hub, post from the orch to a strand that runs outside a tent, and confirm the mail is delivered.

## Merge danger

**Door:** two-way
**Blast radius:** creel
