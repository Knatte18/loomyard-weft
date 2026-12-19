---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `fixture-pair-add-cheap` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (BLOCKING): The Done-when bar is unmet: one pair add goes from 49 to 33 git processes against the at-most-half bar of 24, and no Added after Discussion entry or ruling relaxes it Fix: The bar is 24 or fewer census processes for one AddPair; the branch starts from 49 and reaches 33. The summary names the rest, the tracking-ref write with its reflog and the upstream config writes of each push, and I verified no candidate that reaches 24 without in-process ref and config writes. The run's parent picks one: accept 33 with a ruling recorded through lym loom decision rule, or keep the bar and have the branch make the tracking-ref and upstream-config writes of a first push in process, under the remote-refs lock, which PATTERN-gitrepo-client-boundary must then allow.
- `F3` (MEDIUM): The goal's first Change bullet, folding the pair add's two pushes into one, is not built, and the drop is recorded only in the summary Fix: The bullet's premise does not hold: the code store and the records store are two local repositories in both hub layouts (PATTERN-single-repo-hub keeps the two-repository local geometry), and one git push sends from one object store. The run's parent picks one: rule the bullet dropped with lym loom decision rule, or name another fold it meant, such as one transport per store with the push children shared, for a later round to build.
- `F4` (MEDIUM): The goal's ask to drop the ls-remote where the add just made the branch is not built; the summary keeps both origin probes on every add Fix: The summary's reason is that the probes find a branch a removed pair left on origin, which a locally new branch does not rule out, so the probe is needed exactly when the add makes the branch. The run's parent picks one: rule the bullet dropped with lym loom decision rule, or name the case in which the add may skip a probe for a later round to build.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): cloneRepo now writes the stores' gc.auto and maintenance.auto keys through git clone --config, which PATTERN-fabric-boundary reserves to housekeeping.go alone Fix: In internal/fabricengine/clone.go, restore the clone call to `gitrepo.CloneQuery{}` and drop the comment above it. Then delete the `Config` field and its `--config` loop from `CloneQuery` and `Clone` in internal/gitrepo/setup.go; clone.go is the field's only user (grep for `CloneQuery{` shows recordsprobe.go and resetsubpathcheck.go pass no Config). Remove the `CloneQuery` bullet from _lym/landing/summary.md's What changes. Topology.Add's existing disableStoreAutoGC keeps writing the keys on the first add, as the pattern states.
- `F2` (BLOCKING): The Done-when bar is unmet: one pair add goes from 49 to 33 git processes against the at-most-half bar of 24, and no Added after Discussion entry or ruling relaxes it Fix: The bar is 24 or fewer census processes for one AddPair; the branch starts from 49 and reaches 33. The summary names the rest, the tracking-ref write with its reflog and the upstream config writes of each push, and I verified no candidate that reaches 24 without in-process ref and config writes. The run's parent picks one: accept 33 with a ruling recorded through lym loom decision rule, or keep the bar and have the branch make the tracking-ref and upstream-config writes of a first push in process, under the remote-refs lock, which PATTERN-gitrepo-client-boundary must then allow.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add fixture-pair-add-cheap --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule fixture-pair-add-cheap --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue fixture-pair-add-cheap --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept fixture-pair-add-cheap` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept fixture-pair-add-cheap` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue fixture-pair-add-cheap` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-cheap`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
