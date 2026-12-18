---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `peer-service-pairing` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (MEDIUM): A link opens on the machine name and public key the peer claims in its offer; the frames are keyed with the public discovery token, so nothing proves the peer holds the approved entry's private key, and a link receives this machine's pushed release. Fix: Decision for the parent. Choice one: accept the gap as inside D12's bound (off WSL the source address is the tailnet's own-user check, and in WSL D12 already concedes any tailnet member the proxy admits), and say so in lymnet/peerservice/doc.go under Link and in pattern/PATTERN-peer-join.md under The WSL bound, naming that a link and a release push go to whoever claims an approved peer's name and public key there. Choice two: build a proof of key possession into the link step before pushRelease sends anything, for example a signature by the peer's offered key over both hellos, checked in `link` before RecordMeeting records Linked. Unverified: whether farmwire carries a signature frame; none is in the diff, and farmwire's frame list was read only through the diff.
- `F2` (MEDIUM): The production `lym farm peer-service` mode takes -test-listen and -test-peer flags that make discovery bind and dial loopback addresses in place of the tailnet addresses it read, which PATTERN-peer-join (discovery only on tailnet addresses) and D12's bind criterion rule out for the shipped program. Fix: Decision for the parent. Choice one: accept the flags as the same precedent the serve mode's -test- flags set (refuseUnknownMode's text cites it), since peerServiceTestFlags admits loopback addresses only and the mode still takes the peers-directory lock, and record that ruling so the pattern's bind clause reads as bound to the tailnet outside this loopback exception. Choice two: keep the bind off every flag in the shipped program, for example by having meetOnTestAddresses run only when an environment variable that no unit file sets is present, or by moving the two-service release test to a test-built entry point. Unverified: whether internal/farmlive can reach a non-flag seam, since lymbin.BuildWithLDFlags builds the production lym that test needs for release installs.
- `F3` (LOW): A status read that fails with an error other than ErrNoTailscale returns statusRetry and keeps the old status, listeners and links, so a peer that left the tailnet stays admitted and linked for as long as reads keep failing. Fix: Decision for the parent. Choice one: accept that the last good status stands for a failed read and say so in the Run doc comment and in lymnet/peerservice/doc.go under Discovery. Choice two: count consecutive failed reads in `refresh` and, after a set number, call setStatus(tailnet.Status{}), closeLinksNotAdmitted(func(netip.Addr) bool { return false }) and bind(nil) as the idle branch does, with a row in the discovery test that scripts failed reads in statusScript. Unverified that the new row fails once the count is removed.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add peer-service-pairing --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule peer-service-pairing --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue peer-service-pairing --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept peer-service-pairing` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept peer-service-pairing` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue peer-service-pairing` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
