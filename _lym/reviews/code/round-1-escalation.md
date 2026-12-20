---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `prime-of-hub-picks-foreign-clone` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (MEDIUM): The first Wanted bullet admits a child of the hub's own repository as the hub registry records it, or one with a weft sibling; only the weft-sibling route is built, so a prime whose records sibling is missing now resolves to no prime where it resolved before Fix: Two choices, for the run's parent. (a) Build the registry route: in PrimeOfHub, also admit a child whose origin repository matches the `Repository` field of the hub's `hubregistry.Entry` even when it has no records sibling. Unverified: that hubgeom may import internal/hubregistry under PATTERN-leaf-packages and PATTERN-lym-files, and which fabricengine helper reads a child worktree's own origin, since HubOriginURL reads the hub's. (b) Accept the sibling-only test as meeting the bullet, the reason the change description gives, through a ruling on the record.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): TestListHubs still asserts the old no-prime error text, so the diff breaks it; a tier1 run of internal/viewcli fails on this tree Fix: In internal/viewcli/hubs_test.go, change the `cause` literal in TestListHubs to the text the hub panel now carries: `"no worktree of the hub " + noPrime + " with a records sibling resolves, so its prime is unknown; way forward: " + ...`, keeping the rest of the literal as it is. If F3 changes the way-forward text, the literal takes that text instead. Run `lym gate test --tier 1 ./internal/viewcli` to confirm.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add prime-of-hub-picks-foreign-clone --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule prime-of-hub-picks-foreign-clone --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue prime-of-hub-picks-foreign-clone --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept prime-of-hub-picks-foreign-clone` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept prime-of-hub-picks-foreign-clone` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue prime-of-hub-picks-foreign-clone` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/prime-of-hub-picks-foreign-clone`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
