```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I tested the proposals the fixer carried out as written (F1, F3, F4, F5, F6) and looked for cases where they go wrong. F2 and F7 were applied with the fixer's own choice or wording, so they are out of this lens.

1. **MEDIUM**, decision record D4, the new way forward ("check with `lym peer list` that the link to the receiving machine is linked and takes mail; when it is, ask the operator of the receiving machine to check that the hub … is live there and its creel daemon runs") together with `lym peer list` gaining the meeting record's `linked` and `mail` state.
   - **Summary:** In the stale-record case that D1's Bound now accepts, this way forward sends the operator to the wrong machine and has no step that clears the cause.
   - **Case:** The peer service is SIGKILLed. Per the Open risks entry, the record keeps `Linked` and `Mail` true, and nothing resets it at start. A post goes out on the link route and comes back `bridge-unsettled` at the hour. The operator runs `lym peer list`, which reads that same record through `peerservice.ReadMeetings`, so it prints linked and mail. The operator then asks the other machine's operator to check the hub and daemon, both of which are fine. The real cause is this machine's dead peer service, and no step names `lym peer start`, a restart of the service, or `lym peer join`.
   - **Evidence:** `lymnet/peerservice/link.go:153-191` and `221-234` are the only writers of the record. The changed D1 Bound and Open risks text accepts a stale record "without limit". `lym peer list` gets its state from that same record (the changed D4 text).
   - **Fix direction:** The D4 way forward should also check that this machine's peer service runs, for example by naming the service state `lym peer join` reports, before it sends the operator to the other machine.

2. **LOW**, decision record D5, the new help wording "the hub's or a beam's orch posts to one, over a link that carries mail to that machine without Slack, and otherwise with its slack button on".
   - **Summary:** The help omits the Slack setup condition that the D5 Across machines rule in the same decision states.
   - **Evidence:** The rule says "and otherwise with its slack button on and Slack set up". The help wording, taken from F6's proposal, stops at "with its slack button on". `SendReady` (`internal/creelcli/slackbridge.go:87`) still refuses an unconfigured machine on the Slack route, so the help would state a condition that is not sufficient.

The F1 row (real `slackBridge` on the rig, reply through a carrier program's `DeliverMachine`), the F4 constraint and the F5 split each held against the cases I built. No throwaway repositories were created, and I made no further tool calls.
