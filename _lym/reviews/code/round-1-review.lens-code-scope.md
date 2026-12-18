```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions**

The answer key is the decision record alone. It has no `Added after Discussion` entries and no `## Rulings`, so the decisions are the goal points of the board entry:

- **G1:** send creel mail to another machine over a `lymnet` peer link when one reaches that machine.
- **G2:** send it over the Slack relay when no link reaches the machine.
- **G3:** the Slack relay stays the route that reaches every machine, such as one outside the tailnet or one whose link is down. Operator decision: the relay is never retired and stays the fallback.

**Per change → decision**

- **C1** `lymnet/farmwire/messages.go`: `FramePeerMail` (28) and `FramePeerMailAck` (29), the `PeerMail` and `PeerMailAck` types, `PeerLink.Mail`, plus the pins in `pairing_test.go`. Traces to G1.
- **C2** `lymnet/peerservice/mail.go`, `link.go`, `discovery.go`, `meeting.go`, `doc.go`: the `MachineMail` interface, mail rounds on the link's writer, `takeLetter` and `takeAnswer` on its reader, the mail rate, and `Meeting.Mail`. Traces to G1. `Meeting.Mail` also serves G2 and G3, since it lets the relay tell which machines a link carries mail to.
- **C3** `lymnet/farmserve/modes.go`, `peerservice.go`, `doc.go`: the `Host.Mail` field and its wiring into `Discovery`. Traces to G1.
- **C4** `internal/creelengine/machinemail.go`, `machineinbound.go`, `crossmachine.go`, `doc.go`: the `PeerProgram` carrier through `requireMachineCarrier`, `MachinePeerRefused`, and the way-forward for a refusal over a link. Traces to G1. The dedupe and first-settle-wins notes are forced by running two carriers at once (G1 together with G3).
- **C5** `internal/creelcli/peermail.go`, `doc.go`, and `cmd/lym/farm.go`: lym's `MachineMail` over the daemons of the hubs. Traces to G1.
- **C6** `internal/slackengine/bridgeout.go`, `doc.go`, `export_test.go`: the relay reads the meeting record, leaves a young message to a mail-carrying link for `peerHandover`, and posts it itself after that. Traces to G2 and G3: the relay posts at once when no link carries mail, and posts as fallback after two minutes when one does.
- **C7** `cmd/lym/farmroute_enforcement_test.go`: allowlist entries for `internal/creelcli/` and `lymnet/testkit/netkit/`. Forced by C5 and C9 importing `farmwire`.
- **C8** `lymnet/testkit/netkit/machinemail.go`, `doc.go`, and `cmd/lym/machinemail_integration_test.go`: the stand-in and its contract test. Forced by C2, because `PATTERN-test-stand-ins` and `PATTERN-network-module` need a stand-in for lym held by a contract test.
- **C9** the new rows in `machinemail_test.go`, `bridgeout_test.go` and `meeting_integration_test.go`. Forced: these are the tests of C2, C4 and C6.
- **C10** `docs/overview.md` and the `pattern/PATTERN-agent-addressing.md`, `PATTERN-network-module.md` and `PATTERN-test-stand-ins.md` backgrounds. Forced: rule and doc text that C2 to C6 made stale. Whether the wording of these edits is right belongs to the affected-set lens and the handler.

No change traces to no decision, and no commit carries a `Pattern-Departure:` trailer.

**Per decision → changes**

- **G1:** C1, C2, C3, C4, C5, with C7, C8, C9 and C10 forced. Built, with one narrowing (finding 1).
- **G2:** C6, with C9 forced. Built.
- **G3:** C6, since a link that is down records `Linked` false and the relay posts at once, and a link that carries nothing in time is overtaken after two minutes. No change retires the relay. Built.

**Findings**

1. LOW, class `scope`. Location: `internal/creelcli/slackbridge.go:62-66`, `internal/creelengine/crossmachine.go:176-178`, `internal/creelengine/machineinbound.go:63-66`.
   - **Summary:** G1 is built only for machines where Slack is set up. A post to another machine still has to pass `SendReady`, which refuses "a machine or hub the Slack engine finds unconfigured" and an orch with no slack button. A delivery still needs the daemon's Slack bridge (`errNoBridge`). So two machines joined by a link but without Slack cannot exchange creel mail at all, although a link reaches them.
   - **Evidence:** the record's goal asks to "Send creel mail to another machine over a `lymnet` peer link when one reaches that machine". The only reasoning for the narrowing is the writer's own claim in `_lym/landing/summary.md`: "Posting to another machine still needs what it needed before: an orch with its slack button on and Slack set up". No ruling backs it.
   - **Fix:** either let a post whose receiving machine a mail-carrying link reaches pass without Slack readiness, or have the parent confirm the narrowing. The parent can also file the Slack-less case as a board note.

No tool calls were made. No throwaway repository was created.
