---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `review-branch-own-session` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row,
  or the fixer deferred a carried finding in this round and the round before, so another round would defer it again.
  The detail below, when present, names each such finding and the fixer's reason.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F27` (LOW): A review halted at any row keeps its pair after its branch and pull request are gone; the arbiter accepted the gap, but no added entry of the decision record settles this held finding Fix: Two choices for the run's parent. Accept the gap: the arbiter's ruling on F14 already reads "Accept the gap. The entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it.", with the follow-up board note review-branch-ow-followup-9b92b1; a held finding closes only on an Added after Discussion entry of the decision record that says so, which is the parent's record to make. Or build it: give dobbyengine.RunView a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind return a kind for a halted review with it, removed locally as a landed review is.

### BLOCKING findings of the round's review

- `F24` (BLOCKING): The sampler.land key name is a repeated literal "land" in samplerSettingLookup and in samplerengine's Categories map, against PATTERN-code-conventions' one named constant, and a rename that misses the loomcli copy would let a review's Finalize land the author's branch Fix: In internal/samplerengine/config.go declare one exported constant beside configModule, with a doc comment, such as `// LandKey is the sampler config key that says whether a run describes and lands its change.` and `const LandKey = "land"`. Use it as the key of the Categories entry in ConfigSpec in place of the literal "land" (the struct tag `yaml:"land"` stays, since a tag cannot take a constant). In internal/loomcli/samplerwiring.go samplerSettingLookup replace `key == "land"` with `key == samplerengine.LandKey`; samplerwiring.go already imports samplerengine.
- `F25` (BLOCKING): TestStanding_Stands hand-writes the answers of Standing.OnOrigin, a seam fabricengine.CodeBranchOnOrigin fills in production, including a made-up error, so it stands in for a repository module, which PATTERN-test-stand-ins forbids Fix: Delete TestStanding_Stands from head_test.go and drive Standing.Stands through the real origin read in internal/reviewtask/file_integration_test.go, which already builds a hubforge hub at tier1. In a new subtest or a second table in TestFile, build `standing := reviewtask.HubStanding(h.Location)` and replace only `standing.Heads` with a scriptedHeads of states (1 open, 2 closed, 3 merged); scriptedHeads answers values of reviewtask's own Head type for a seam reviewtask's own githubHeads fills, so it may stay. Rows over h's origin, which TestFile already gives the branches hanf/login and feature/no-pull-request: (hanf/login, 2) stands; (feature/absent, 0) does not; (feature/absent, 1) stands; (feature/absent, 2) and (feature/absent, 3) do not; (feature/absent, 4) is an error, since scriptedHeads fails a number it lacks. For the unreadable-origin row, provoke the error in the real module through a second hubforge.CopyHub whose prime's origin URL is set with `gitkit.Git(t, prime, "remote", "set-url", "origin", <a path that does not exist>)` and assert Stands returns an error. Unverified: that fabricengine.CodeBranchOnOrigin (remoteHeadTip through ls-remote) returns an error, not false, for an origin path that does not exist; if it returns false, drop that row and name it in a Loosened-Check trailer with that reason. Unverified: that the moved rows still fail once Stands is broken.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add review-branch-own-session --by parent`.
Record every other call on the run with `lym loom decision rule review-branch-own-session --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept review-branch-own-session` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add review-branch-own-session --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept review-branch-own-session` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
