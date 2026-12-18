```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guarantee and claim about existing code in the record. Three claims break: the Open risks hour bound and D4's rationale (both MEDIUM), and the geometry constraint (LOW).

**Claims attacked**
- D1 Bound, "linked and mail-taking at the moment of the post": held. The gate reads the record at the post, and a drop after the read is outside the bound as written.
- D1 Bound, "a record that does not read counts as no link": held.
- D1, "the gate takes only the shortname from the hub's Slack geometry": held. `SlackGeometry` fails only when no per-user directory resolves, and then the peer directories would not resolve either.
- Constraint, "the Slack geometry builds file paths only and reads no token or setup file": broken, finding 3.
- Constraint, "a meeting is linked only when both sides approve": broken for a short window, folded into finding 1.
- Constraint, "mail-taking only when both sides set `Mail`": held (link.go:173).
- Constraint, "a link closing records its meeting as closed": held on every graceful end. Context cancel, `closeLinksNotAdmitted`, the `ErrInstalled` exec and a discovery re-run all reach `dropLink` (link.go:214-233, discovery.go:386). It breaks on a crash, finding 1.
- Constraint, "the relay posts nothing the Slack route would refuse": held. `sendOne` checks the button and `lym approve`, and a running relay implies tokens and setup.
- Constraint, "a message no carrier settles comes back at the outbound hour": held (machinemail.go:117-130, 319-343).
- Constraint, "delivery reads only `Names` on the bridge": held (machineinbound.go:70-84).
- Open risks, "the bound is that hour; nothing is sent wrong": broken, finding 1.
- D4 Rationale, "a message comes back unsettled or held `button-off` when the link drops": broken, finding 2.
- Support-log rejection of existing-paths F2, "no post D1 lets through reaches `peer-unapproved`": held. A button-on orch on a configured machine already passes the Slack route.
- D3 Rationale on the two copies of the rule: held.

**Findings**

1. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, Open risks, and D1 Bound.
   The hour bounds each message, but nothing bounds how long the record stays stale. Every post keeps passing the gate for as long as it does.
   - Counterexample: the peer service is killed by SIGKILL, OOM or power loss while it holds a link. On restart, `Discovery.Run` starts with an empty `d.links`, and nothing rewrites the meeting record at start.
   - `dropLink` never runs for the dead link. Only a fresh exchange with that peer, in `link()`, rewrites the record.
   - If the peer is offline, or this machine runs no discovery (no tailscale), the record shows `Linked`+`Mail` indefinitely. On a machine without Slack, every post is then accepted and silently returned an hour later, with no refusal at post time.
   - Second path: link.go:157-160 records `Linked: held != nil` with `Approves: false`. That is a linked record while the peer no longer approves, until the next `stillApproves` check.
   - Evidence: lymnet/peerservice/discovery.go:156-190 (Run never touches meetings), link.go:157-160 and 221-233, farmserve/peerservice.go:197-224.
   - Fix: say the staleness is unbounded and choose. Either accept it as written, or bound it with a liveness check, such as the peer service's lock in the peers directory being held.
2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D4.
   The rationale says link-route messages come back because the link drops. A message also comes back unsettled while the link is up.
   - Counterexample: the receiving machine has no live hub with that shortname, or that hub's daemon is down. `PeerMail.Deliver` returns an error, sends no answer and re-offers the letter every minute until the sender's hour returns it as `bridge-unsettled`.
   - D4's step, checking with `lym peer list` that the link is up, then shows the link up. A machine without Slack is left with no step it can take.
   - Evidence: internal/creelcli/peermail.go:20-24 and 126-131 (an error means no answer, so the letter is offered again), and lymnet/peerservice/doc.go Mail section ("A host that gives no answer has no answer sent").
3. **LOW, consistency.** Location: `_lym/discussion/decision-record.md`, Constraints, the Slack geometry line.
   "Builds file paths only and reads no token or setup file" is not exact. `SlackGeometry` reads the hub's shortname through `CreelGeometry`. `SlackMachine`, through `githubclient.CredentialDir`, runs `migrateCredentials` outside a tent, which moves older token files.
   It fails only when no per-user directory resolves. The conclusion that it reads on a machine without Slack still holds.
   - Evidence: internal/hubgeom/slackgeom.go:26-44 and 51-61, internal/githubclient/credentialdir.go:46-59.
   - Fix: state the actual reads and the one failure case.

**Tool calls**
1. Grepped `hubgeom.SlackGeometry` and `DeliverMachine`'s checks: the context lacked the geometry constraint's code and the receiving-side check.
2. Grepped `SlackMachine` and `githubclient.CredentialDir`: needed to see what the geometry reads below `SlackGeometry`.

I created no throwaway repository.
