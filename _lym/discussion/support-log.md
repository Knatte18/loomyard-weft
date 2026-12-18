# Support log — creel machine mail over a peer link without Slack

## Interview

Autonomous session: no operator turns. The design rests on the board entry, the landed commit `3d6c0fa12` and four lookups.

### Turn 1 — the board and the prior run

- The entry names two blocks: `SendReady` on a post, and the daemon's Slack bridge on a delivery.
- No `Decision for creel-machine-ma-followup-2b2ddd:` note exists on the board.
- The prior run's records (in the weft worktree of `creel-machine-mail-peer-links`) hold no rationale for the button gate; its arbiter ruled F6 and F3 as a narrowing and filed this entry.
  The operator's 2026-12-17 decision there keeps the Slack relay as fallback.

### Turn 2 — what the code does today

- `SendReady` checks: sender is the hub's or a beam's orch, its button is on, and the machine and hub have Slack set up. Only `postMachine` and `replyAcrossMachinesLocked` call it.
- `DeliverMachine` reads only `Names` from the bridge, and every daemon gets the bridge; a delivery needs no Slack. So the entry's second half is wording, not behaviour.
- The link opens only on approval on both sides, and its meeting record says linked and mail-taking; the relay already reads it for its two-minute handover.
- The relay checks the button and `lym approve` per message, so it never posts what the Slack route would refuse.
- Peer approval is machine-wide for the link; its per-hub list is for gate work.

### Turn 3 — design picks (auto-picks)

- Link route skips button and Slack setup; keeps the hub-or-beam-orch check. Recommended over keeping the button, which a machine without Slack cannot press.
- Unreadable meeting record: no link for the gate.
- One shared reader of link-carried machines for gate and relay.
- No per-hub mail grant.

### Turn 4 — lens review

Every fork returned a report.

- interactions F1 (LOW, the non-orch refusal still names a slack button on the link route): fixed; D2 now says that refusal names no slack button.
- interactions F2 and walkthrough F2 (LOW, the first D1 criterion claimed journaling from a bridge-only test): fixed; the criterion claims the bridge's answer.
- interactions F3 and leanness F6 (LOW, the reply criterion left its test open): fixed; a creelengine row with the `creelfake` bridge records the machine the gate is asked about, for post and reply.
- bound-breaker F1 (MEDIUM, the tier 1 `Outbound` assertion runs on the `creelfake` bridge and passes on the merge base): fixed; the row is dropped, and the tier 0 bridge and creelengine rows carry D1.
- bound-breaker F2 and walkthrough F3 (LOW, the delivery constraint rested on a test that uses a stand-in bridge): fixed; the constraint cites `DeliverMachine` calling only `Names` and `newSlackBridge` wiring `machinename.Names`.
- bound-breaker F3 (LOW, the link route still reads the hub's Slack geometry): fixed; D1 says it takes only the shortname from it, and a constraint records that the geometry reads paths only.
- walkthrough F1 (LOW, D2 spoke of one refusal where `SendReady` has several): fixed; D2 covers every Slack-route refusal.
- existing-paths F1 (MEDIUM) and bound-breaker F4 (LOW), the way forward of an unsettled or `button-off` return names only Slack: fixed; new D4 adds `lym peer list` to those two ways forward.
- existing-paths F2 (LOW, the relay's `peer-unapproved` notice during a link stall grows more common): rejected; D1 opens the gate only where the button is off, where the relay reports `button-off` before its approval check, or where Slack is unset and the relay does not run, so no new post reaches that notice.
- leanness F1 (LOW, old D4 changed nothing): fixed; its facts moved to Constraints, and D4 now holds the way-forward change.
- leanness F2 (LOW, the auto-mode assumptions repeated D1): fixed; each is one line with a pointer.
- leanness F3 (MEDIUM) and board-scope (LOW), the per-hub grant sat in Open risks though settled: fixed; moved to Constraints.
- leanness F4 (LOW, the plan-writer notes repeated the decisions): fixed; the section is cut.
- leanness F5 (LOW, the Goal listed `SendReady`'s checks): fixed; the Goal names the gate only.
- leanness F7 (LOW, the ruling's date sat in Scope): fixed; moved to the fallback constraint.

## Rejected alternatives

- Keep the slack button on as a gate on the link route: a machine without Slack has no button to press, so the task's goal fails.
- Let any orch strand, such as a task's orch, post over a link: widens who posts across machines past the hub and beam orchs the button check names today; nothing asks for it.
- Add a per-hub mail grant from the approval's hub list: the list is for gate work on hubs whose farm is on, so a hub with its farm off could no longer get mail; a design of its own.
- Change `DeliverMachine` to take letters without a bridge: every daemon has one and delivery reads only names, so nothing would change but code.
- Treat an unreadable meeting record as a link: would open the gate on a guess.
- Keep the relay from holding `peer-unapproved` for a link-carried machine (existing-paths F2): no post D1 lets through reaches that hold.

## Review rounds

### Round 1

- F1 (BLOCKING): the post and reply criterion moves from `creelfake` rows in creelengine to one `TestCreelCLI` row on a real `slackBridge`; a Constraint records `PATTERN-test-stand-ins`.
  The reply half holds: a carrier program's client delivers an inbound machine message in that harness, as its `DeliverMachine` row does.
- F2 (MEDIUM): Open risks states the stale meeting record with its writers; D1's Bound accepts it, since a lock probe would disturb a starting peer service.
- F3 (MEDIUM): `lym peer list` gains each approved peer's `linked` and `mail` state; Scope and a Constraint record it.
- F4 (MEDIUM): D4 names the receiving side's step and both causes of an unsettled return; a Constraint pins `PeerMail.Deliver`.
- F5 (LOW): D2 splits its link step by meeting state.
- F6 (LOW): D5 and Scope add the post help and the two daemon field comments.
- F7 (NIT): the geometry Constraint names what `SlackGeometry` reads and when it fails.

### Round 2

- F1 (MEDIUM): the D1 refused cases hold a linked, mail-taking meeting for another machine, so a gate that ignores the machine fails them; the reply half gains a refused twin, and the row uses `newSlackBridge`'s seams.
- F2 (MEDIUM): D4's first check says what `lym peer join` reports and that it refuses in a tent, sends a not-linked or no-mail link to D2's steps, and drops the claim that the first check clears a stale record.
- F3 (LOW): D1's Bound replaces the lock-probe reason of round 1's F2 with the hour bound, and accepts a revoke made while the peer service is down.
- F4 (LOW): D2's steps name the operator for `lym peer approve`, `lym peer join` where this machine already approves, this machine's own service for a meeting not linked, and both machines for a link not taking mail.

## Question ledger

- Q1 (auto-pick): does the slack button's state gate link mail? No; D1.
- Q2 (auto-pick): which senders pass on the link route? The hub's and beams' orchs only, as today; D1.
- Q3 (auto-pick): unreadable meeting record? No link for the gate; D1, D3.
- Q4 (auto-pick): does delivery need a change? No, wording only; D5 and Constraints.
- Q5 (auto-pick): tented budget on the link route? Counts as before; Constraints.
- Q6 (auto-pick): per-hub mail grant? Not added; Constraints.
- Q7 (auto-pick): does a held or returned message's way forward name the link? Yes, `lym peer list`; D4.
