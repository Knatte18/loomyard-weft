---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `creel-machine-mail-peer-links` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): The PATTERN-network-module rule, in PATTERN.md and its background, says lym reaches lymnet through its API and its two interfaces, but the diff adds a third crossing interface, peerservice.MachineMail, and no declared PATTERN change rewords the rule. Fix: This needs a PATTERN change only the run's parent can declare. Option one: the parent declares the change, and the fixer rewords both the Rule line in pattern/PATTERN-network-module.md and the PATTERN-network-module line in PATTERN.md from "its two interfaces" / "two interfaces" to "its interfaces", or names the three: farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail. Option two: the parent rules the third interface out, and the mail seam is redesigned so that no new interface crosses into the module.
- `F6` (LOW): The goal is to send creel mail over a peer link when one reaches the machine, but a post still needs Slack set up and the orch's slack button on (SendReady), and a delivery needs the daemon's Slack bridge. Two linked machines without Slack exchange no mail, and only the change description's own claim backs that narrowing. Fix: This is a choice for the run's parent. Accept the narrowing, keeping the relay ready for every message as its fallback and filing the Slack-less case as a board note. Or let a post to a machine that a mail-carrying link reaches pass SendReady without Slack readiness, and let DeliverMachine take a link's letter in a daemon without the Slack bridge.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The PATTERN-network-module rule, in PATTERN.md and its background, says lym reaches lymnet through its API and its two interfaces, but the diff adds a third crossing interface, peerservice.MachineMail, and no declared PATTERN change rewords the rule. Fix: This needs a PATTERN change only the run's parent can declare. Option one: the parent declares the change, and the fixer rewords both the Rule line in pattern/PATTERN-network-module.md and the PATTERN-network-module line in PATTERN.md from "its two interfaces" / "two interfaces" to "its interfaces", or names the three: farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail. Option two: the parent rules the third interface out, and the mail seam is redesigned so that no new interface crosses into the module.
- `F2` (BLOCKING): netkit.StandInMachineMail's Outbound and Settle stand in for creel's take and settle in TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending, but no contract test holds them to creelcli.PeerMail. PATTERN-test-stand-ins admits only contract-tested lymnet stand-ins, and the diff's new background sentence that exempts them ("held by review alone") is an undeclared weakening of that rule. Fix: Extend TestMachineMail_TheStandInAnswersAsTheCarrierDoes so that it posts a machine message from the hub's orch to beta::<shortname>:orch on the in-process daemon. Then compare creelcli.PeerMail.Outbound("beta") with the stand-in's Outbound after Hold of the same letter, call Settle on both with an empty refusal and with a refusal, and assert that each then stops answering the letter from Outbound. Finally, delete the sentence "Its take and settle of outbound letters is held by review alone." from pattern/PATTERN-test-stand-ins.md, and drop "for which letters it takes and refuses" there and in pattern/PATTERN-network-module.md. Unverified: whether a cmd/lym test can post machine mail as an orch strand to the in-process daemon (on Linux a strand claim is accepted only from the strand's pane; I read no creelfake seam for it). If no such seam exists, this becomes a decision for the parent: build the seam, or declare the exception as a PATTERN change.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add creel-machine-mail-peer-links --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule creel-machine-mail-peer-links --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue creel-machine-mail-peer-links --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept creel-machine-mail-peer-links` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept creel-machine-mail-peer-links` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue creel-machine-mail-peer-links` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
