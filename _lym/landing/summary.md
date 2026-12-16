# Judge a creel sender tented by its own launch, not its hub's switch

Creel judged every strand of a hub with `shuttle.tenting` on as tented, the hub's orch included.
The orch starts outside tenter, with no seccomp filter and no `LYM_TENTED`,
yet its mail to an untented strand of another hub was dropped as sent from a tent.
`senderTented` in `internal/creelengine/tenting.go` read the hub's switch for a strand sender, and nothing else.

A strand sender is now tented when its own last launch record says so.
A program or EXTERNAL sender in a strand's pane was already judged that way, so both now share one path:
the sender's network namespace first, then the launch record of the strand whose pane it runs in.
A sender in no pane is judged by its namespace alone, as before, and a record that cannot be read still counts as tented.

The refusal's way forward is fixed too.
Mail from a tented sender to another hub's or machine's untented orch asked for that orch's relaunch under tenter,
and no orch starts under tenter.
The refusal now names a post to the orch of the sender's own hub, which takes tented mail and can carry the text on.
When the sender is itself that orch, it names a relaunch of the sender outside tenter.
Mail to any other untented strand still names the receiver's relaunch under tenter.
In one hub, an inject into an orch of the hub names a post to that orch for a command as well as for a text.

## Design decisions

- An untented strand sender is still placed by the strand identity records while the hub's tenting is on or cannot be read.
  A tented session can rename its own strand in reed's state and so take an untented strand's launch record;
  the identity records, which no tent writes, catch that.
  The placement check for strand senders is therefore unchanged from before.
- The hub's tenting switch now places senders and no longer tents them.
- The way forward is worded in `tentedReceiverWayForward`, used by the returned-message notice across hubs and by the drop across machines.
  The relaunch wording for a non-orch receiver still comes from the `Tenting` seam.
- `refuseTentedInject` loses its text-or-command flag:
  an orch cannot be relaunched under tenter, so a post to it is the way forward for both.
- The study `docs/research/area-trial-lyt-steps-4-7.md`, which reported both findings, gets its preamble and index outcome updated.
  `pattern/PATTERN-agent-addressing.md` states the new sender rule and way forward.

## Tests

- `TestDaemon_TentedSenderMail` covers the regression row `GuardsTheGoal_AnUntentedOrchOfATentingHubReachesAnUntentedStrand`.
  It fails without the fix, since the switch alone made the orch tented.
  Strand rows now take their tenting from the launch record.
  A strand with an unreadable launch record counts as tented.
  An untented strand whose hub switch cannot be read, or whose identity records cannot be read, is placed or refused as before.
- `TestDaemon_CrossHubTentedMail` gains a row for mail to the other hub's orch.
  Its returned notice must name `lym creel post ly:orch "<text>"`.
- `TestStore_TentedMachineMail` checks that a tented orch's dropped mail names its relaunch outside tenter.
- `TestStore_TentedSenderMail` gains a program's command inject into the hub's orch, whose refusal names a post to it.

## Merge danger

**Door:** two-way
**Blast radius:** creel
