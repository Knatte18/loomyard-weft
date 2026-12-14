---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `tent-git-host-runs` has stopped at round 1 and is `awaiting` a decision.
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

- `F4` (BLOCKING): The new destroy.go executors run none of the containment, ownership, dirtiness and force checks that PATTERN-fabric-boundary requires of every executor beyond its three named exceptions Fix: Two choices for the run's parent. (a) Gate moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex and pushOwnBranchLeased through checkPathRequest, reading ownership without unconfined git on the tented worktree. (b) Declare a PATTERN-fabric-boundary change whose Destruction chokepoint names these host-git executors and what guards each (compare-and-swap, lease, no-follow access, confinement), and edit pattern/PATTERN-fabric-boundary.md to match. The base file already holds ungated executors beyond the three, such as switchWorktree, so (b) should name the rule they all meet.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A tented merge-in with HEAD on an older commit passes the dirt check and reverts own-branch commits in the merge commit, because dirt is judged against HEAD while the merge moves the index from the own tip Fix: In host mode (m.f.host != nil) make readDirty, which runs both before and under the write lock, refuse unless HEAD resolves to m.f.own.Tip. Read it with m.f.code.VerifyCommit("HEAD"), which runs through the confined handle, and refuse with newMergeGuardError naming `git switch <own branch>` as the way forward; put the refusal text in internal/fabriccore/hostrun.go with rows in TestHostRunRules. Add a subtest to TestHostMerge_StepsActOnTheOwnBranchOnly that detaches HEAD at an ancestor of the own tip and expects the refusal with the branch unmoved. The existing ADetachedHeadStillMergesOntoTheOwnBranch detaches at the own tip and stays valid.
- `F2` (BLOCKING): A link planted at the records git dir's index is not refused, so the host's unconfined git add writes through it and creates the target file anywhere the user can write Fix: In refuseLinkedRecordsGitFiles add "index" to the git-dir list and "config", "packed-refs" and "refs" to the common-dir list. Also call it before the first records-side git of a host run, not only before the write lock, since status reads run earlier: at the start of onHostFabric, and for the webster reset through UseHostRecords returning its error. In moveOwnRef check "refs/heads/"+own.Name beside the reflog, and in ResetMoving add "refs/remotes/origin/"+own.Name to linkable, so a linked refs directory refuses too. Name the unchecked objects directories as a bound in internal/fabricengine/doc.go. Add a row to TestHostMerge_StepsActOnTheOwnBranchOnly that plants the records index link with plantLink. Verified on git 2.53.0 for index; that git config and packed-refs writes follow a link is not verified here.
- `F3` (BLOCKING): HostGit.copyIndex removes a file outside destroy.go, against PATTERN-fabric-boundary, and the destructive guard does not ban the new no-follow removal and rename calls Fix: Move the fsx.RemoveBelow call of the stage directory's index into a function in internal/fabricengine/destroy.go and call that from copyIndex. Add "fsx.RemoveBelow(" and "fsx.RenameBelow(" to destructiveGuardBannedTokens in cmd/lym/destructiveguard_test.go; grep internal/fabricengine for other callers first, which the diff does not show.
- `F4` (BLOCKING): The new destroy.go executors run none of the containment, ownership, dirtiness and force checks that PATTERN-fabric-boundary requires of every executor beyond its three named exceptions Fix: Two choices for the run's parent. (a) Gate moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex and pushOwnBranchLeased through checkPathRequest, reading ownership without unconfined git on the tented worktree. (b) Declare a PATTERN-fabric-boundary change whose Destruction chokepoint names these host-git executors and what guards each (compare-and-swap, lease, no-follow access, confinement), and edit pattern/PATTERN-fabric-boundary.md to match. The base file already holds ungated executors beyond the three, such as switchWorktree, so (b) should name the rule they all meet.
- `F5` (BLOCKING): fabriccli gains imports of shuttleengine, shuttleengines and strandbroker and builds a shuttle runner, which PATTERN-fabric-boundary's Fabric isolation forbids Fix: Replace InstallBrokerDial and brokeredRunner with one seam in fabric's vocabulary that takes a location, a step and paths and returns the host's answer bytes, its refusal text and an error. Implement it outside fabriccli, for example as an exported function in internal/creelcli that builds the runner and calls RunKindWith, and install it from cmd/lym/main.go. fabriccli must then import none of the three packages; refuse with a way forward when the seam is not installed instead of calling a nil func.
- `F6` (BLOCKING): Fabric parses git's HEAD and MERGE_HEAD formats itself, which PATTERN-gitrepo-client-boundary gives to gitrepo and dotgit Fix: Add exported parsers to internal/dotgit (or internal/gitrepo) that take the file's bytes: one for HEAD answering the branch or detached, one for MERGE_HEAD answering the commits. Use them in hostMergeHeads, in HostGit.ResetInPlace (hostgit.go, the "ref:" prefix test) and in HostHeadOnOwn, and change fabriccore.HostResetHeadRefusal to take the parsed branch name instead of the file content, updating its TestHostRunRules rows. ReadTentFile still does the no-follow read.
- `F7` (BLOCKING): The host conclude takes its merge record from Fabric state set by a reader, not from its action, against PATTERN-fabric-core's rule that an action carries every input of its runner Fix: In concludeAnswer set Record: &record on the ActionMergeConclude action. In runHostMergeConclude read action.Record (WarpSource, Message, Source for the default message) and remove hostMergeState.record with its writes in checkHostRecord and runHostMergeStart. Update any fabriccore flow rows that compare the conclude action's fields.
- `F8` (BLOCKING): Test support is duplicated across packages, against PATTERN-test-isolation: the transcript path encoding in two packages and the host-git policy install and approval in three Fix: Move the shared steps into one kit under internal/testkit/: writing a Master transcript (hostResetTranscript in internal/webstercli/hostreset_test.go and the copy in seedReportHead), and installing the shipped hostgitpolicy/grants.yaml into tenting.HostGitConfigDir and approving it (fabricengine's two broadhost tests, hostreset_test.go, approveHostGitPolicy). The kit's import limits (internal/testkit/enforcement_test.go) are not verified against these helpers.
- `F9` (BLOCKING): The new tests write a Claude transcript line and a batch report by hand, stand-ins PATTERN-test-stand-ins forbids Fix: Write the report with websterengine.WriteReport in newHostResetFixture and in seedReportHead. Take the transcript line from a recording with its source named, such as one of internal/shuttleengine/claudeengine/testdata/*.jsonl, held by the testkit kit of F8. Whether a recording there fits an audit with no writes is not verified.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add tent-git-host-runs --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule tent-git-host-runs --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue tent-git-host-runs --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept tent-git-host-runs` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add tent-git-host-runs --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept tent-git-host-runs` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tent-git-host-runs` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
