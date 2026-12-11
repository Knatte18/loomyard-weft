---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `tenter-placeholders-state-probe` has stopped at round 1 and is `awaiting` a decision.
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

- `F2` (BLOCKING): Every tented child now gets a TMPDIR that is a session directory, against the PATTERN-lym-files rule that no code hands a child a TMPDIR that is not a run directory; the diff neither lands a PATTERN change nor carries a Pattern-Departure trailer. Fix: The constraint conflicts with the board entry, which asks for a per-session TMPDIR that lym creates under lym_temp. The constraint wins, and a run directory cannot serve, since its lock dies with the starter and Root.Sweep then removes it under the live session. The run's parent picks one: (a) declare a change to PATTERN-lym-files that admits a session directory, created 0700 with an `s` prefix, never swept, and taken as its root's like a run directory, as a child's TMPDIR, and land that text in pattern/PATTERN-lym-files.md § Temp root (lines 113-123) in this diff; or (b) drop the tmpdir fill and Confinement.TempDir from this run and file a board note for a design that keeps the rule.
- `F3` (MEDIUM): The board entry asks for a per-session temporary directory for tmpdir, but the diff keys one directory on the worktree root, shared by every start from it and never swept; no ruling accepts that. Fix: Leave the code in place and defer to the run's parent, who either accepts the per-worktree directory, whose reason the change description gives (a revival rebuilds its line from an untrusted stored line and knows no session identity), or asks for a per-session directory along with its cleanup. Building the second needs a session key that revivals can reach, and the diff has none.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The records and records_git_dir placeholders get the code worktree's anchor (r.anchorPath, dirs.Anchor, location.AnchorPath()), not the task's records worktree <task>-weft, so the weft gets no grant and a subpath anchor fails every tented start. Fix: Pass the records worktree, which configengine.Dirs.Records already holds (filled from fabricengine.RecordsWorktree in fabricengine.ConfigDirs). In internal/shuttleengine/config.go add a field `RecordsDir string `yaml:"-"`` beside BoltDir, documented as the records checkout paired with the worktree and empty outside a hub, and set `cfg.RecordsDir = dirs.Records` next to `cfg.BoltDir = dirs.Board` (config.go:235). In internal/shuttleengine/tenter.go pass `dirs.Records` instead of `dirs.Anchor` in CodeRunConfinement and RevivalWrap, and `r.cfg.RecordsDir` instead of `r.anchorPath` in checkTenterStart, dropping the comment that calls a hub runner's anchor the records worktree's root. In internal/claudecli/machine.go:346 pass `cfg.RecordsDir` (cfg is loaded from fabricengine.ConfigDirs(location) at machine.go:329) instead of `location.AnchorPath()`. In internal/tenting/tenting.go forAgent, fail with an error naming the placeholder when records or records_git_dir is declared and recordsRoot is empty, since dotgit.Read("") would read the process cwd. Rewrite the comments that say the records worktree holds the anchor of dirs (CodeRunConfinement, RevivalWrap, PlaceholderRecords, shuttleengine/doc.go's `records` line). In internal/shuttleengine/tenter_test.go give the hub fixture a records checkout of its own with a .git entry, declare records_git_dir in its grants.yaml, and make hubLine expect that path, not worktree/sub/dir. Unverified: that every Runner in a hub gets its Config from LoadConfig with fabricengine.ConfigDirs; I did not read each NewRunner call site's config source.
- `F2` (BLOCKING): Every tented child now gets a TMPDIR that is a session directory, against the PATTERN-lym-files rule that no code hands a child a TMPDIR that is not a run directory; the diff neither lands a PATTERN change nor carries a Pattern-Departure trailer. Fix: The constraint conflicts with the board entry, which asks for a per-session TMPDIR that lym creates under lym_temp. The constraint wins, and a run directory cannot serve, since its lock dies with the starter and Root.Sweep then removes it under the live session. The run's parent picks one: (a) declare a change to PATTERN-lym-files that admits a session directory, created 0700 with an `s` prefix, never swept, and taken as its root's like a run directory, as a child's TMPDIR, and land that text in pattern/PATTERN-lym-files.md § Temp root (lines 113-123) in this diff; or (b) drop the tmpdir fill and Confinement.TempDir from this run and file a board note for a design that keeps the rule.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add tenter-placeholders-state-probe --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule tenter-placeholders-state-probe --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue tenter-placeholders-state-probe --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept tenter-placeholders-state-probe` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add tenter-placeholders-state-probe --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept tenter-placeholders-state-probe` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tenter-placeholders-state-probe` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tenter-placeholders-state-probe`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
