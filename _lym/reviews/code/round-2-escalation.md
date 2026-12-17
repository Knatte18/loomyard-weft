---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `lym-dir-outside-anchor` has stopped at round 2 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The board entry asks that a commit adding a root _lym/.lym path be refused and that the existing commit-guard tests be extended. The diff halts the landing in Finalize and extends autorun_test.go instead, leaving fabriccore.CommitGuard and TestCommitGuard untouched. Fix: Leave the code in place and defer this finding to the run's parent. The arbiter's ruling arbiter-r1-7770d5 already says: "Keep the Finalize landing halt in internal/landingshed/straylymdirs.go as the entry's commit guard, tested in the existing autorun_test.go." Its premise holds in the code: internal/fabriccore/commitguard.go decides only which merge state refuses a commit. The finding was held by the parent, and the record has no added entry that settles it, so this round cannot resolve it. The parent either accepts the gap as the ruling states or asks for a commit-time refusal beside fabriccore.CommitGuard with rows in TestCommitGuard.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): shellguard now imports internal/lymdirs, but PATTERN-leaf-packages closes shellguard's import set to the standard library, agentname, gateslot and langtable, and the diff widens only the package's own allowlist test and doc.go, not the constraint Fix: Take the directory names out of shellguard and have its caller supply them. In internal/shellguard/straylymdirs.go, add a field `DirNames []string` to StrayLymDirs (doc: the names of the directories lym keeps under the anchor alone, such as its tracked and its cache directory). Delete the package-level strayLymDirNames and use stray.DirNames in strayLymDirsRow wherever strayLymDirNames is used now. Drop the lymdirs import. In internal/shuttleengine/config.go, withStrayLymDirs fills `DirNames: []string{lymdirs.LymDirName, lymdirs.DotLymDirName}` (shuttleengine already imports lymdirs in creelhooks.go and attach.go). In internal/shellguard/rows_test.go, remove internal/lymdirs from allowedImports and fill sampleStray's DirNames. A _test.go file may import lymdirs, since TestLeafInvariant_AllowlistOnly checks non-test files only. In internal/shellguard/doc.go, change the closing sentence back to naming only the standard library and the packages that own the raw go row's environment variables. The other choice is to keep the import and have pattern/PATTERN-leaf-packages.md's internal/shellguard section admit internal/lymdirs, with its reason. That is a PATTERN change no declaration in this round covers, so it is the parent's call, not the fixer's.
- `F2` (BLOCKING): The F1 fix made strayLymStop decide from the task head's and branch point's trees, but the change description _lym/landing/summary.md still says it halts on each changed root path "that still exists in the worktree". Its Tests section also says the test lands "a path the worktree no longer holds". Both contradict the code that lands. Fix: In _lym/landing/summary.md, under ## Landing check, replace the sentence "For each one whose first segment is `_lym` or `.lym` and that still exists in the worktree, it halts the landing." with: For each one whose first segment is `_lym` or `.lym`, it halts the landing when the task head's tree holds the path and the branch point's tree does not, whatever the worktree holds. Add one sentence naming the new `PathsAt` seam: `fabricengine.Fabric.PathsAt`, wired in `internal/loomcli` and stubbed in envkit. Under ## Tests, replace "a path the worktree no longer holds" with: a path the task head no longer holds, and a path the branch point already holds. Leave the rest of the description as it stands.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add lym-dir-outside-anchor --by parent`.
Record every other call on the run with `lym loom decision rule lym-dir-outside-anchor --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept lym-dir-outside-anchor` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add lym-dir-outside-anchor --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept lym-dir-outside-anchor` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/lym-dir-outside-anchor`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
