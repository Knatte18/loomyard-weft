---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `git-reads-in-process` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): The Done-when is not met: the newest tier1 git_calls for internal/fabricengine in lym gate report is 5,422, and the bar is at most 4,209 (half of 8,418); no Added after Discussion entry or ruling accepts the shortfall. Fix: The bar is the fabric engine's tier1 git_calls in `lym gate report`, at most 4,209 (half of 8,418). It starts from 5,422, the `latest` tier1 row of `lym gate report --slug git-reads-in-process` for internal/fabricengine, measured 2026-12-19T15:07:40 after HEAD a9d7915. The candidates I read are the reads gitrepo still runs through runChecked: rev-list (7 sites, among them CountCommits at internal/fabricengine/destroy.go:708), log (7), ls-tree (5), cat-file (5), rev-parse (3), merge-base (2) and show (1). I did not verify that moving them reaches the bar. The writer's own count puts 2,163 transport and 2,575 fixture-setup processes in the before census, and they overlap. Two choices for the run's parent: accept 5,422, about a 36% fall, as the outcome; or keep the bar, which needs the remaining reads moved and fixture-setup git in the fabricengine rig cut, measured again with lym gate report.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Done-when is not met: the newest tier1 git_calls for internal/fabricengine in lym gate report is 5,422, and the bar is at most 4,209 (half of 8,418); no Added after Discussion entry or ruling accepts the shortfall. Fix: The bar is the fabric engine's tier1 git_calls in `lym gate report`, at most 4,209 (half of 8,418). It starts from 5,422, the `latest` tier1 row of `lym gate report --slug git-reads-in-process` for internal/fabricengine, measured 2026-12-19T15:07:40 after HEAD a9d7915. The candidates I read are the reads gitrepo still runs through runChecked: rev-list (7 sites, among them CountCommits at internal/fabricengine/destroy.go:708), log (7), ls-tree (5), cat-file (5), rev-parse (3), merge-base (2) and show (1). I did not verify that moving them reaches the bar. The writer's own count puts 2,163 transport and 2,575 fixture-setup processes in the before census, and they overlap. Two choices for the run's parent: accept 5,422, about a 36% fall, as the outcome; or keep the bar, which needs the remaining reads moved and fixture-setup git in the fabricengine rig cut, measured again with lym gate report.
- `F2` (BLOCKING): PATTERN-code-conventions: the new code repeats literals that already have a named constant: "refs/heads" and "refs/heads/" (localHeadsPrefix), the glob set `*?[\` (refGlobCharacters), and "HEAD" (plumbing.HEAD). Fix: In internal/gitrepo/refscan_inprocess.go, branchCheckoutsInProcess: replace `strings.TrimPrefix(value.name, "refs/heads/")` with `strings.TrimPrefix(value.name, localHeadsPrefix)`, and the pattern `[]string{"refs/heads"}` with `[]string{strings.TrimSuffix(localHeadsPrefix, "/")}`. localHeadsPrefix is an unexported const in internal/gitrepo/refnamespace.go:10, in the same package. In reflogFile, replace `case ref == "HEAD":` with `case ref == string(plumbing.HEAD):`; plumbing is already imported. In internal/gitrepo/treereads.go, isPlainPathspec: replace the literal `*?[\` in strings.ContainsAny with refGlobCharacters, or with one new package constant both functions share if a pathspec glob set should be named apart from a ref glob set. The "logs" directory name in reflogFile becomes a named constant too.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add git-reads-in-process --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule git-reads-in-process --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue git-reads-in-process --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept git-reads-in-process` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept git-reads-in-process` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue git-reads-in-process` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/git-reads-in-process`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
