```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case.

**D1** — case: the hub orch on machine A, with no Slack tokens, no hub setup and its button off, posts to `B::sn:orch`. The link record shows `Linked && Mail`.
- `postMachine` gets the bridge, which every daemon has. It calls `Names`, parses the address and passes `requireOrchSender`.
- It then calls `SendReady`, which per D1 also needs the receiving machine.
- `SendReady` first calls `hubgeom.SlackGeometry`. That builds paths only and reads no token or setup file, so it does not fail on a machine without Slack. `hasButton` then gets the shortname it needs.
- The meeting record says linked and mail-taking, so the post passes. It is journaled pending and taken by `PeerMail.Outbound` on A.
- The link carries it, B's `DeliverMachine` stores it with the trusted stamp, and A settles it delivered.
- A reply from B's orch goes through `replyAcrossMachinesLocked` with `original.SendingMachine = A`, passes the same way, and its reply-to matches A's outbound entry.
- Purpose met.

**D2** — case: no link and no Slack. The current check order refuses on the button first ("press the button on its status bar"), which a machine without Slack cannot act on. D2 adds `lym peer approve` to that refusal. Purpose met, provided the plan applies D2 to every Slack-route refusal: missing button, button off and not configured. As written, D2 says "the refusal", singular (finding 1).

**D3** — case: the relay's handover and the send gate both read one meeting record. The relay keeps "unreadable → post everything" and the gate keeps "unreadable → Slack check". Each step gets the same machine set. Purpose met.

**D4** — case: on A, Slack is set up, the button is off, and a link-route post goes out but the link stalls.
- After 2 minutes `sendOne` reports `button-off`. That is a hold, and the message stays pending.
- If the link delivers later, the settle wins. Otherwise the message comes back at the outbound hour with the existing notice.
- Nothing reaches Slack that the Slack route would have refused. Purpose met.

**D5** — case: a daemon with the bridge wired gets a link letter. Only `Names` is read, so the wording change matches the behaviour. Purpose met.

Findings:

1. **LOW** — D2. The record speaks of "the refusal", but `SendReady` has three Slack-route refusals: no button, button off, and not configured (`RequireConfigured`'s own error). On a machine without Slack, the one that fires first is "button off". If only one text gets the second way forward, the operator still reads only "press the button".
   - Evidence: `SendReady` refusal order in `internal/creelcli/slackbridge.go`.
   - Fix: say that every Slack-route refusal reached with no link names `lym peer approve`.
2. **LOW** — Acceptance criteria, first D1 bullet. It says the post "is journaled as pending machine mail", but it puts that in a `TestSlackBridge` row, which can only check the bridge's answer, not journaling.
   - Evidence: `TestSlackBridge` tests the bridge alone; journaling happens in `creelengine.postMachine`.
   - Fix: phrase that bullet as the bridge answering ready. Journaling is already covered by the D1/D4 Outbound assertion in `TestMachineMail_TheStandInAnswersAsTheCarrierDoes`.
3. **LOW** — Constraints. "already delivers a link letter … into a hub with no Slack setup" comes from what the test does, not from a pinned fact. Nothing checked that its hermetic state holds no `slack.json` or setup file.
   - Evidence: the claim rests on the subagent's reading. The walk shows delivery reads no Slack state at all, so the claim holds whatever the test's fixture holds.
   - Fix: reword it as "delivery reads no Slack state", which is shown by `DeliverMachine` calling only `Names`.

Tool calls:
- grep of `SlackGeometry` in `internal/hubgeom`: my context did not show whether `SendReady`'s first step, the geometry read, fails on a machine without Slack. It does not; it builds paths only.
