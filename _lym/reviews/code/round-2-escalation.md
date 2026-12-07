---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-uv-go-tiers` has stopped at round 2 and is `awaiting` a decision.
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

- `F12` (MEDIUM): The entry's first idea, that the farm sends uv and node to a Go hub's tiers without a hand install, is still only documented; this hub's gate.farm.toolchains lists only dotnet Fix: Defer to the run's parent; no change to the target is asked of the fixer. The two choices: accept the gap, as the arbiter's ruling arbiter-r1-1e9e5f in the record's Rulings section already does ("the documented route ... is this run's deliverable for the entry's first idea", follow-up board note farm-uv-go-tiers-followup-1e9e5f); or have the hub orch or the operator apply `lym config gate --set farm.toolchains=[dotnet,python,typescript]` from the prime worktree and then run `lym gate farm pair`. gate.farm.toolchains is hub-wide config, which a task session may not write.

### BLOCKING findings of the round's review

- `F13` (BLOCKING): run.go grows from 999 lines at the merge base to 1004, past PATTERN-file-length's 1000-line cap, and cmd/lym/filelength_test.go's ratchet does not list it Fix: Bring internal/gatecli/run.go from 1004 lines to at most 1000, with no ratchet entry. Verified candidates, together 999 lines: (1) in report (run.go:817-823), replace the five lines `host := record.Host` / `if result.toolSkipsHere {` / `host = ""` / `}` / `printLine(...toolSkipLine(runLabel(run), host, ...))` with one line `printLine(e.request.stderr, toolSkipLine(runLabel(run), result.toolSkipHost(), record.ExitCode, result.toolSkips))`, and add to internal/gatecli/farmroute.go (766 lines, package gatecli) a method `func (r tierResult) toolSkipHost() string` that returns "" when r.toolSkipsHere is set and r.record.Host otherwise, with the doc comment `// toolSkipHost returns the farm machine r's tool skips skipped on, empty when they skipped on this machine.`; report's record copies result.record's Host unchanged, so the line names the same machine (-4). (2) Rejoin runEnd.toolSkipped's two-line doc comment (run.go:327-328) as one line under 120 characters: `// toolSkipped is set when a test of the run skipped for what its host lacks, so its pass is not carried.` (-1).
- `F14` (BLOCKING): tierrun.go grows from 1064 lines at the merge base to 1068, past its entry of 1064 in cmd/lym/filelength_test.go's ratchet, which PATTERN-file-length says may only shrink Fix: Bring internal/gatecli/tierrun.go from 1068 lines to at most 1064, leaving its ratchet entry at 1064 (or lowering it to the new count if the file ends shorter). Verified candidates in the tierResult struct, together 1064 lines: (1) replace the two fields at tierrun.go:87-90 with one declaration `toolSkipsHere, failedHere bool` under the one-line comment `// toolSkipsHere and failedHere say toolSkips skipped, or the run failed, on this machine after a farm attempt passed.` (-2); (2) join rerunWait's two-line comment (tierrun.go:76-77) into `// rerunWait is the slot wait of a rerun that took local slots of its own after a farm attempt; zero otherwise.` (-1); (3) join the last two lines of slicePressure's comment (tierrun.go:59-60) into `// Every stop of it was a slice-pressure kill; no test failed, and no package failed without its binary killed.` (-1). Each joined line stays under 120 characters of text.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add farm-uv-go-tiers --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule farm-uv-go-tiers --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-uv-go-tiers --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-uv-go-tiers` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-uv-go-tiers --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-uv-go-tiers` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-uv-go-tiers` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-uv-go-tiers`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
