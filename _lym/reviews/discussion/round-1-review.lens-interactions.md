```yaml
lens: interactions
outcome: reported
```

Task: interactions-lens review of the discussion record's decisions, pair by pair.

**Pairs checked**
- D1 × D2 (send gate, link route vs Slack-route refusals): mostly held. Broken for a meeting that is linked but not mail-taking (F2).
- D1 × D3 (gate and relay read one rule): held. An unreadable record sends the gate to the Slack check and the relay posts everything, so neither passes what the other drops.
- D1 × D4 (link-route posts vs the way forward on return): broken (F1, F3).
- D1 × D5 (gate semantics vs corrected wording): broken. A user-facing statement outside D5's closed list stays false (F4).
- D1 × fallback constraint (relay reports `button-off` before its approval check): held.
- D1 × tented-budget constraint: held. `spendSlackBudget` runs on both routes in `postMachine` and `replyAcrossMachinesLocked`.
- D1 × delivery constraint (no Slack state read on delivery): held.
- D2 × D4 (send-time `lym peer approve` vs return-time `lym peer list`): broken through D4's command (F1).
- D3 × D1 acceptance criteria: held.
- Open risks × D4 (a stale record comes back "with D4's way forward"): broken (F1).
- AC D1 rows × D1 (ready on a machine with no Slack, button off): held. The bridge's geometry is a seam in `TestSlackBridge`.
- AC Review D4 × D4: holds as written, but it checks wording that is false (F1).
- AC Review D5 × D5: broken, the same file list as F4.

**Findings**

F1. MEDIUM, design, `_lym/discussion/decision-record.md` D4 (also Open risks)
- D4 tells the operator to "check with `lym peer list` that the link to the receiving machine is up". `lym peer list` cannot show that.
- Its `link` field is the fixed string "approved here", built from the peer record. `runList` never reads the meeting record.
- So the way forward for a D1 message that came back unsettled or `button-off` names a check that shows nothing about the link. The Open risks line leans on the same text.
- Evidence: `internal/peercli/list.go:41-53` (`runList`, `"link": "approved here"`). `internal/peercli/join.go:50` is the only peercli reader of `peerservice.ReadMeetings`.
- Fix: name a command that shows the meeting record's linked and mail state, or have D4 add that state to `lym peer list` with its bound.

F2. LOW, design, decision-record.md D2
- D2's no-link refusals name "a peer link to that machine through `lym peer approve`" as the way forward.
- D1 also falls back to those refusals for a meeting that is linked but not mail-taking. There both sides have already approved each other, since `link` records `Linked=true` only when both approve, and `Mail` needs `theirs.Mail`. That case means the other side's service runs without mail, for example an older lym.
- `lym peer approve` is then a step already taken.
- Evidence: `lymnet/peerservice/link.go:157-173`, `lymnet/peerservice/link.go:389`.
- Fix: D2 words the way forward for a linked meeting without mail separately, for example update lym on the receiving machine.

F3. LOW, design, decision-record.md D4 (against D1's link route)
- A D1 message can stay unsettled while the link stays up. This happens when the receiving machine has no live hub with that shortname, or that hub's daemon does not run.
- In that case `PeerMail.Deliver` returns an error, no answer is sent, and the link offers the letter again each minute until the hour return.
- D4's rationale assumes the message comes back only "when the link drops". Its added step, checking that the link is up, gives no action when the link is up.
- Evidence: `internal/creelcli/peermail.go:132-160` (Deliver errors on a missing live hub or an unreached daemon), `lymnet/peerservice/doc.go` Mail section ("A host that gives no answer has no answer sent").
- Fix: D4's way forward for the unsettled return also names the receiving machine's hub and daemon running.

F4. LOW, scope, decision-record.md D5 and Scope (doc list)
- D1 lets an orch with its button off post over a link. The `lym creel post` help still says "only an orch with its slack button on posts to one".
- That help is outside D5's closed file list and outside the D5 review criterion, so it stays false after the change.
- Evidence: `internal/creelcli/cli.go:374-375`.
- Fix: add `internal/creelcli/cli.go`'s post help to D5, Scope and the D5 criterion, and state the sentence it should say.

Tool calls (no throwaway repositories created):
1. grep of `internal/peercli` for meeting reads: to see whether `lym peer list`, which D4 names, reads link state. The manifest lacked peercli.
2. Read of `internal/peercli/list.go` and `join.go` spans: to confirm what `runList` outputs for a peer's link.
3. Read of `internal/peercli/list.go:27-60`: the peer row construction, which the previous span did not cover.
