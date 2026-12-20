---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `dobby-pass-wave-followup-a0c69b` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F3` (MEDIUM): Case 1 of the Goal is closed only while hook writes come less than shedverbs.DriverBeatStale (90s) apart; a driver handling a yield or error stop that runs one tool call longer than that, such as lym gate test, writes no hook record until it ends, so the dobby gives a probe pass at every probe tick for that call Fix: No hook on either engine fires during a tool call (claude touches the stamp only at PostToolUse, PreCompact and PostCompact, internal/shuttleengine/claudeengine/settings.go buildSettings; codex only at PostToolUse, internal/shuttleengine/codexengine/command.go hookSettings), so no fixer change closes this gap with the records this diff reads. The parent chooses: (a) accept the gap for tool calls longer than shedverbs.DriverBeatStale, and have the fixer state it in the change description's Design decisions and in the DriverRecords.Session doc; or (b) build a record that a running tool call keeps fresh, which needs a design outside these hook files.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): childDriverRecords adds a new bare "shuttle" literal for the shuttle config module name, which PATTERN-code-conventions forbids where a named source exists Fix: In internal/battencli/dobbyreads.go:593, replace the literal argument "shuttle" with shuttleengine.ConfigSpec().Name, so the line reads `cfg, err := shuttleengine.LoadConfig(fabricengine.ConfigDirs(pair), shuttleengine.ConfigSpec().Name)`. ConfigSpec is exported from internal/shuttleengine/config.go:172 and is already used this way at internal/strandbroker/handlerfacts.go:64; battencli already imports shuttleengine.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add dobby-pass-wave-followup-a0c69b --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule dobby-pass-wave-followup-a0c69b --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue dobby-pass-wave-followup-a0c69b --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept dobby-pass-wave-followup-a0c69b` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept dobby-pass-wave-followup-a0c69b` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue dobby-pass-wave-followup-a0c69b` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-a0c69b`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
