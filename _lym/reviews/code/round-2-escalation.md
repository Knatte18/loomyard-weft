---
round: 2
cause: decision
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `kde-window-placement-build` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F27` (BLOCKING): The machinecli tests still hand-write stand-ins for kwinplace.Spawn and for kwinplace.OpenWindow's answer, which PATTERN-test-stand-ins forbids, and no added decision-record entry covers it Fix: Held for the run's parent. Two choices: (a) accept the gap, the parent ruling that card 14's seam fakes stand, listed in docs/research/no-fake-other-modules.md; (b) build what is missing: drive the real kwinplace.Spawn from the machinecli tests through a recording wrapper that passes each call on, which needs a tier1 test with a lymbin-built lym and a hub fixture, plus an opener that can answer placing true without a real Konsole, which does not exist today. Unverified: whether machinecli's fixtures can be rebuilt on hubforge for this.

### BLOCKING findings of the round's review

- `F27` (BLOCKING): The machinecli tests still hand-write stand-ins for kwinplace.Spawn and for kwinplace.OpenWindow's answer, which PATTERN-test-stand-ins forbids, and no added decision-record entry covers it Fix: Held for the run's parent. Two choices: (a) accept the gap, the parent ruling that card 14's seam fakes stand, listed in docs/research/no-fake-other-modules.md; (b) build what is missing: drive the real kwinplace.Spawn from the machinecli tests through a recording wrapper that passes each call on, which needs a tier1 test with a lymbin-built lym and a hub fixture, plus an opener that can answer placing true without a real Konsole, which does not exist today. Unverified: whether machinecli's fixtures can be rebuilt on hubforge for this.
- `F28` (BLOCKING): The read-only contract test leaves fields lym reads uncompared with the recordings (kscreen name, enabled, priority; window desktops, output, minimized, stacking; tile padding and windows), against PATTERN-test-stand-ins Fix: In TestContract_TheRealKWinAnswersAsRecorded (package kwinplace), compare field names, not values, between the real answers and the recordings. For the query, build per line kind the set of JSON keys of the payloads, for tiles lines also the keys of the objects in their tiles array, over `lines` and over `recorded`, and assert the sets are equal. For kscreen, call runner.call(ctx, kscreenProgram, "-j"), decode its outputs array and neve-kscreen/kscreen.json (readRecording) into []map[string]any, and assert that every real output holds the keys name, enabled and priority, as every recorded one does. Today a renamed priority key reads as 0 on every output and the test still passes. tier3 is the operator's run, so the change is compiled only.
- `F29` (BLOCKING): recordedExec answers isScriptLoaded with a hand-written failure, errors.New("KWin does not answer"), where PATTERN-test-stand-ins asks that a failure it answers be a recorded one Fix: In internal/kwinplace/runner_test.go replace the stateErr field with a bool, say hangState, that makes the isScriptLoaded case wait on <-ctx.Done() before it takes e.mu and then return nil, ctx.Err(), so the failure is the runner's own per-call timeout and nothing is written by hand. In ScriptThatStaysLoadedStopsTheNextRun set answers.hangState = true and runner.callTimeout = 20 * time.Millisecond before the last Apply, and assert errors.Is(err, context.DeadlineExceeded) with the two existing substring checks.
- `F30` (BLOCKING): The new relative-directory row calls raw os.Getwd, which PATTERN-cwd-resolution bans outside lymcwd (the guard test scans production files only, so it does not catch it) Fix: In internal/reedcli/window_test.go replace os.Getwd() with lymcwd.Getwd(), import github.com/Knatte18/loomyard/internal/lymcwd, and drop the os import if nothing else in the file uses it.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which only the parent accepts. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
File every call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling accept kde-window-placement-build` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add kde-window-placement-build --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept kde-window-placement-build` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/kde-window-placement-build`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
