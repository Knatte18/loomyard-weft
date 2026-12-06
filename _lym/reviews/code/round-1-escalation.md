---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `area-session-folders` has stopped at round 1 and is `awaiting` a decision.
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

- `F5` (MEDIUM): The narrowing is decided once, when shuttle stores a strand's lines, and never when reed replays them. A task strand stored before its hub's area was turned on, or before this change landed, resumes inside the area with the hub's whole domain. Fix: Two choices. Accept the gap: state in docs/overview.md's area paragraph and in the change description that a strand launched before the area was on resumes unnarrowed until it is launched afresh. Or build revival-time wrapping: have reed store a strand's provider line apart from the session-end tail that endSessionLine appends, and have the area's revival filter wrap only the provider part when it is not already wrapped. The tail must stay outside the narrowing, since its `lym reed remove` needs the tmux socket. That filter is the one areacli/inside.go:256, reedcli/cli.go:127 and battencli/wire.go:1376 install through SetRevivalFilter. Wrapping the whole stored line is not a sound fix, because of that tail.
- `F6` (MEDIUM): The Decision says each session gets only the folders its role needs. Every session of the prime keeps the hub's whole domain, whatever its role, and the diff gives no per-role reason for that as it does for the orch, driver, tackler and piecer. Fix: Two choices. Narrow the prime's sessions that start no strand, such as intake and triage, to the prime worktree, the Bolt checkout and their git directories, with the same ruleset path task sessions take. Or keep every prime session hub-wide, and name the reason per role in NarrowsToPair's doc comment and in docs/overview.md, as the diff already does for the four exempt roles.
- `F7` (MEDIUM): The Design asks for the Bolt checkout parts a session reads. The diff grants the whole Bolt checkout with every right but connect, so a narrowed session can rewrite the hub's config, stencils, specs and board that hub-wide sessions load. Fix: Two choices. Grant the Bolt checkout read and execute only, and grant write on just the subpaths a task session's own verbs write. The change description names logs, run-process records, gate slots, the area's engine config directories and the Go caches; the fixer finds each path through fabriclayout and lymdirs and lists it in SessionPlaces. Or keep the whole-checkout write grant, and name in docs/overview.md and SessionPlaces.Bolt's doc that a narrowed session can still rewrite what hub-wide sessions read from it.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Task-worktree roles that start strands still narrow, and a narrowed session cannot reach the hub's tmux socket, so the card gate's cold fixer and webster's verify fixer can no longer start inside an area. Fix: Make the hub-wide role list cover every role whose session starts a strand. Change NarrowsToPair to take the hub-wide roles as a parameter, `NarrowsToPair(strandName string, hubWideRoles []string)`, and delete the package variable hubWideRoles. In internal/areacli/session.go#narrowSession, pass a list built from agentname.RoleOrch, agentname.RoleDriver, agentname.RoleTackler, agentname.RolePiecer, websterengine.MerriamStrandRole, weaverengine.BatchStrandRole, gatefixer.RoleVerifyFixer and gatefixer.RoleGateFixer. A check of `go list -deps` shows that none of those three packages imports areacli, so the imports make no cycle. Unverified: whether any other role runs `lym gate card-verify`, `lym gate test --gate card` or `lym webster fix-verify`. Before finalizing the list, grep contracts/stencils for those verbs and add the role of every stencil that names one. Update NarrowsToPair's doc comment, the areaengine doc.go paragraph and the docs/overview.md sentence that lists the roles keeping the area's domain. In internal/areaengine/session_test.go#TestSessionDomain, add one row each for `lym:feat:webster` and `lym:feat:weaver` that keeps the hub.
- `F2` (BLOCKING): The new pane line names the lym binary as a bare `lym` taken from PATH. PATTERN-child-processes requires a pane command that names this binary to resolve it through selfexec.LymBinary. Fix: Give SessionLaunchLine a parameter for the binary path, `SessionLaunchLine(sh shell.Shell, lymBinary, line string)`, and build the line with `sh.Invoke(lymBinary)` in place of `sh.Invoke("lym")`. In internal/shuttleengine/areasession.go#inAreaSession, resolve the path with selfexec.LymBinary() and pass it. inAreaSession must then return `(Launch, error)`, and each of its four call sites returns that error through its existing error path. These are run.go#launch, relaunch.go#relaunchForReprompt, accountrelaunch.go#relaunchUnderAccount and open.go#Open. In session_test.go, change the ProviderLineRunsThroughTheVerb row to pass a literal path such as `/opt/lym/bin/lym`, and expect `'/opt/lym/bin/lym' area session --command '...'`.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add area-session-folders --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling continue area-session-folders --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept area-session-folders` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/area-session-folders/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/area-session-folders/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/area-session-folders/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/area-session-folders/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/area-session-folders`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add area-session-folders --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/area-session-folders`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept area-session-folders` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue area-session-folders` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/area-session-folders`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
