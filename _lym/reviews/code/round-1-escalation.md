---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `secret-files-in-code-commits` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F11` (LOW): The board entry asks that agents' own plain git push be covered or reported to the parent as open; the change leaves it open and says so in the description, but the decision record holds nothing that shows the parent accepted it. Fix: Leave the code and the Left open section in place and defer this finding to the run's parent. The record it needs is a ruling that accepts the gap, or one that asks for it to be closed, since the edit directives of both engines still permit an agent to push its own worktree's commits.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Discarding a task branch pushes an archive tag of its local code tip to origin with no secret-file check, so cancelling a run whose push was refused publishes the secret file. Fix: Keep an unpublishable code tip off origin in both archive-tag flows. (1) In internal/fabriccore/taskbranchdiscard.go add a field to DiscardFacts, such as LocalTipWithheld, saying that a push of LocalTip would publish a secret file. In DiscardOriginRule, when it is set, leave LocalTip out of tips: use only OriginTip when that is not empty, and return an empty Answer when both leave nothing. The local tag DiscardRule already made keeps the commits on this machine, and the tag of OriginTip still covers the delete on origin. (2) Fill the field in discardRead.readOrigin (internal/fabricengine/taskbranchdiscard.go) after origin's branch is fetched, for a LocalTip that is not empty, from holdsPublishableCommit(repo, repoDir, LocalTip) in internal/fabricengine/secretfiles.go; set it on every path that finds an origin remote, the early return for an absent origin branch included. (3) OwedTagPushes (internal/fabriccore/teardownchild.go:145) pushes leftover code tags the same way: in teardownRun.readLocalSides (internal/fabricengine/remoteteardown.go:243) drop from facts.Code.LocalTags each tag whose commit holdsPublishableCommit rejects; how a tag resolves to its commit there is unverified. Add a row to the DiscardOriginRule table in internal/fabriccore/taskbranchdiscard_test.go for a withheld local tip with and without an origin tip. Name both flows in the bullet the diff added to pattern/PATTERN-fabric-boundary.md and in the change description.
- `F2` (BLOCKING): The new push refusal names the config key as fabric.yaml's secret_paths instead of fabric.secret_paths rendered through configengine.KeyName, which PATTERN-config-key-names requires. Fix: In SecretFileError change the text "or fabric.yaml's %s adds" to "or %s adds", and say in its doc comment that key is the key's full name. fabriccore may not import configengine, so the engine passes the full name: in internal/fabricengine/secretfiles.go replace the three uses of SecretPathsKey, in refuseSecretFiles, holdsPublishableCommit and readUnpushed, with configengine.KeyName("fabric", SecretPathsKey) and import internal/configengine there. Pass "fabric.secret_paths" as the key in the SecretFileIsRefusedBeforeThePush row of internal/fabriccore/pushside_test.go. Leave the older commit refusal in commit.go as it is.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add secret-files-in-code-commits --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule secret-files-in-code-commits --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue secret-files-in-code-commits --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept secret-files-in-code-commits` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept secret-files-in-code-commits` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue secret-files-in-code-commits` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/secret-files-in-code-commits`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
