---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `draft-after-start` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F5` (LOW): The Worktree-Create row's second claim pulls the board and writes the run status over a draft that another machine pushed first, so that machine's set-status answered ok while the run goes on Fix: Defer to the run's parent, with two choices. Accept the gap: it needs set-status on a machine other than the run's owner within the seconds of a start, and the change description already names it. Or build it: planOwnerWrite leaves a draft task unwritten under a Claim and reports it in a new field of OwnerWrite, claimBoardEntry refuses the row on that report with the release as way forward, and the status seam's halted transition at Worktree-Create, which goes through SetRunStatus and admits every entry, must then leave that draft standing too. Without the last part the halt itself writes over the draft.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The changed test scripts the board's claim by hand in the ClaimStart seam, a new stand-in for boardengine that PATTERN-test-stand-ins forbids Fix: In TestFreshStartCommitsWorktreeCreateThroughTheSeam, replace the closure that returns !drafted with one that records its arguments and passes the call to a real board. Build that board in the subtest with boardengine.New(boardengine.Config{Path: t.TempDir(), Readme: "Home.md", DesignPrefix: "proposal-", Types: []boardengine.Label{{Name: "bug"}}, SkipGit: true}), as internal/boardengine/runlock_test.go does at tier0. File the task with UpsertTask(slug c.slug, title, kind task, labels [bug]), which leaves it a draft, and set c.owner.ClaimStart to call board.ClaimRunStart. After the refused hook, check that the entry still reads draft, then release it with board.SetStatus(c.slug, nil) in place of drafted = false. After the second hook, check that the entry reads "starting · Worktree-Create". Keep the existing assertions on the refusal text, the absent status, the commits and the recorded claims. Unverified: that the test still fails once the claim is taken out of seedAbsentStatus; check it by removing the call once.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add draft-after-start --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule draft-after-start --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue draft-after-start --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept draft-after-start` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/draft-after-start/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/draft-after-start/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/draft-after-start/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/draft-after-start/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/draft-after-start`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/draft-after-start`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept draft-after-start` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue draft-after-start` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/draft-after-start`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
