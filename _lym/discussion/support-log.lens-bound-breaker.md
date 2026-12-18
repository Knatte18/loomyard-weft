```yaml
lens: bound-breaker
outcome: reported
```

Task: break the record's bounds, guards and claims about existing code, with counterexamples (bound-breaker lens).

**Findings**

1. **MEDIUM** — Acceptance criteria, the D1/D4 row ("a post that passed on the link route is handed out by `creelcli.PeerMail` `Outbound` … an assertion added to `TestMachineMail_TheStandInAnswersAsTheCarrierDoes`, tier 1"): this assertion cannot reach the changed gate.
   Evidence: `startMachineMailDaemon` in `cmd/lym/machinemail_integration_test.go` wires `Bridge: creelfake.NewBridge(machine)`, not `newSlackBridge`. The test already posts `alpha::<orch>` with no Slack setup and no meeting record, and `Outbound` hands the post out today. So the assertion passes on the merge base and pins nothing about D1.
   Fix: put the end-to-end proof where the real bridge runs, meaning a daemon wired with `newSlackBridge` plus a meeting record written through `peerservice.RecordMeeting`. Otherwise drop the row and let the tier-0 `TestSlackBridge` rows carry D1.

2. **LOW** — Constraints, the first bullet ("`TestMachineMail_TheStandInAnswersAsTheCarrierDoes` … already delivers a link letter … into a hub with no Slack setup"): the claim is true but rests on a stand-in bridge.
   Evidence: the same `creelfake.NewBridge` wiring. The claim that delivery needs no Slack still holds, because `DeliverMachine` calls only `Names` and the real `Names` is `machinename.Names`. But this test does not show that for the real daemon's bridge.
   Fix: cite `DeliverMachine` calling only `Names` and `newSlackBridge` wiring `machinename.Names` as the evidence, and keep the test as a supporting reference only.

3. **LOW** — D1 bound ("It reads neither the slack button's state nor the Slack setup"): the gate still reads the hub's Slack geometry first.
   Evidence: `SendReady` opens with `b.geometry()`, which is `hubgeom.SlackGeometry`. That calls `SlackMachine()`, `os.Executable()` and `machinename.Name()` and returns their errors as they are. It reads only paths, not tokens or setup, so it does not break the goal. But a failure of `SlackMachine` refuses the link route with an error that reads as a Slack error.
   Fix: say that the link route takes only the shortname and paths from the geometry, or that it reads the shortname from the creel geometry.

4. **LOW** — D4 ("A message no carrier settles comes back to its sender at the outbound hour with the existing notice"): the notice can name the wrong way forward.
   Counterexample: the machine has Slack configured, the orch's button is off, the post passes on the link route, and then the link drops. After the 2-minute handover, `sendOne` reports a hold of `button-off`. At the hour, `returnDueMachineLocked` returns the message with `cmp.Or(entry.HoldReason, MachineUnsettled)`, so the reason is `button-off`. The sender is told the button blocked a message the button never gated.
   Fix: accept this as stated, or decide that a link-route message's return reason names the link.

**Claims attacked**
- A link opens only when both sides approve (`link.go`, `!own.Approves || !theirs.Approves`): held.
- Mail-taking needs `Mail` on both sides, so a peer running an older lym is not mail-taking: held.
- The relay posts nothing the Slack route would refuse (button, approval, configured): held. The identity check runs at the gate on both routes, so no message from a sender that is neither the hub's nor a beam's orch is ever journaled.
- The tented budget counts on either route (`spendSlackBudget` in `postMachine` and in the reply path): held.
- The reply path goes through the same gate, and the receiving machine checks its own meeting record symmetrically: held.
- A stale "linked" record is bounded by the outbound hour (`returnDueMachineLocked` returns at the deadline whatever hold is recorded): held.
- An unreadable record gives a different answer to the gate and to the relay: held. The worst case is that both carriers send, and the store-once deduplication absorbs it.
- Machine rename: an address with an old name does not match `meeting.Machine`, so the post falls back to the Slack route. Harmless; held.
- Delivery needs no Slack: held, with the weak evidence in finding 2.
- The per-hub grant gap is already in Open risks; nothing new.

**Calls made**
- `hubgeom.SlackGeometry`: to see what the gate reads before the button check; my context had only the call.
- `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` body and `returnDueMachineLocked`: to verify the test's setup and the return reason at the hour; neither was in my context.
- `startMachineMailDaemon` bridge wiring: to check whether the test exercises the real gate; my context did not show it.
