---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `creel-machine-mail-peer-links` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F3` (LOW): Peer-link mail still needs the orch's slack button and Slack set up to post (SendReady), and the daemon's Slack bridge to deliver, so two linked machines without Slack exchange no creel mail. The parent ruled on this but recorded no added entry, so the held finding stays open. Fix: This is the parent's call, and the code needs no change for it. The parent's ruling arbiter-r1-2b2ddd says: Accept the narrowing that peer-link mail still needs the orch's slack button and the daemon's Slack bridge, so the trust gate on cross-machine posts stays as it is, with the follow-up filed as the board note creel-machine-ma-followup-2b2ddd. The choices are to accept the narrowing as ruled, or to let a post to a machine a mail-carrying link reaches pass SendReady without Slack readiness, with DeliverMachine taking a link's letter in a daemon that has no Slack bridge.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Rule line of PATTERN-network-module still says lym reaches lymnet through its API and its two interfaces, and the PATTERN.md line (PATTERN.md:8) still says two interfaces. Three interfaces now cross into the module: farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail. The arbiter ruled this reword as fixer work and it did not land. Fix: Carry out ruling arbiter-r1-4d76c2 (the fixer rewords "its two interfaces" in the Rule line of pattern/PATTERN-network-module.md and "two interfaces" in its PATTERN.md line to "its interfaces"). In pattern/PATTERN-network-module.md line 8, replace "lym reaches it through its API and its two interfaces" with "lym reaches it through its API and its interfaces". In PATTERN.md line 8 (the PATTERN-network-module entry), replace "lym reaches it only via its API and two interfaces" with "lym reaches it only via its API and its interfaces". Change nothing else in either line.
- `F2` (BLOCKING): A message both carriers bring is not stored once, as the creelengine package doc (internal/creelengine/doc.go:552-553), the change description and the PATTERN-agent-addressing rule claim. DeliverMachine (internal/creelengine/machineinbound.go:100) refuses a repeat whose post time differs as an id clash. PeerMail.Deliver hands creel the sending creel's post time (letter.Posted). The relay's reader hands it the Slack timestamp of the relay's post (slackMessageTime(message.TS), internal/slackengine/bridgein.go:286 and 357), and the bridge envelope carries no post time. The two always differ. So the second carrier's copy is refused with the id-clash refusal: through the relay, the receiving reader posts a refusal notice in the bridge channel telling the sender to post the text anew; through the link, the sender's hub settles the message returned as peer-refused if the relay has not settled it yet. The case the dedupe exists for, a link that dropped after the receiving hub took a letter but before its answer went back, followed by the relay posting it after the handover, takes this path. The creelengine row AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo misses it because it delivers one machineMail value, with one post time, by both carriers. Fix: Make a repeat delivery that differs from the held one only in its post time count as the same message. In DeliverMachine (internal/creelengine/machineinbound.go:100), drop `!held.RemotePosted.Equal(mail.Posted)` from the id-clash condition, so a repeat whose receiver, reply-to and body match is answered with the held id. Then update the clash wording on that path (machineinbound.go:107 says "with another receiver, reply-to, post time or body") and the doc lines that list post time among the clash fields: DeliverMachine's own doc at machineinbound.go:48 and the creelengine package doc line "A delivery that differs from the stored message in receiver, reply-to id, post time or body is refused as an id clash." In TestStore_MachineInbound (internal/creelengine/machinemail_test.go), make the row AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo deliver the relay's copy with a Posted one minute later than the peer program's copy, so the row fails on today's code. The other way is to carry the sending creel's post time in the bridge envelope and have the reader pass it as Posted. That changes the Slack envelope another binary reads and is a one-way change, so it is not proposed here. Unverified: whether an existing row of TestStore_MachineInbound pins an id clash on post time alone; if one does, it changes with this fix, and that test change needs a Loosened-Check trailer on the fix commit naming this finding as the cause. Also unverified: that the edited row fails once the post-time comparison is restored.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add creel-machine-mail-peer-links --by parent`.
Record every other call on the run with `lym loom decision rule creel-machine-mail-peer-links --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept creel-machine-mail-peer-links` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept creel-machine-mail-peer-links` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
