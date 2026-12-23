---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `away-for-auto-and-slack` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F7` (LOW): A slash command the operator types in the orch's pane does not end their away and gets the away line, though the board entry says a line they type there ends it. Fix: Choose one. Accept the gap: say in the help of `lym slack back` and of `lym slack hook`, in docs/overview.md's slack entry and under Known limits of the change description that a slash command does not end the away. Or build what is missing: HookInput empties the prompt of every slash command (typedInstruction in internal/shuttleengine/claudeengine/signals.go), so the hook would need the command's name from the engine, and would have to except the commands lym types itself, such as `/clear`, `/compact` and `/reload-plugins`.
- `F8` (LOW): An orch's away state is dropped only when the relay retires an orch with a channel, a button or a bridge, so a beam removed on a hub without Slack leaves it behind and a new beam of the same name starts as away. Fix: Choose one. Accept the gap, which the change description already lists under Known limits. Or build what is missing: a removal of the orch's entry at the beam's own teardown, which works with no relay; dropAway is unexported in package slackengine, so it would need an exported form, and the teardown site was not read and is unverified.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The four tmux recordings were edited by hand to hold the new toggle line, which PATTERN-test-stand-ins forbids: a recording is taken from the real thing, never written by hand. Fix: Record all four again from real tmux: run `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write <absolute path of internal/testkit/tmuxrec/testdata>` in the foreground, which rewrites session-ends.json, session-not-started.json, session-paste.json and session-start-stop.json. Then run the same call without -tmuxrec.write and commit the four files. In `_lym/landing/summary.md`, drop the bullet of `## To check by hand` that says they were edited by hand and that the test was not run. This review recorded them into a scratch directory with that call: the first differing lines of each file were the date and the tmux session times, and the test passed over the committed files.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add away-for-auto-and-slack --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule away-for-auto-and-slack --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue away-for-auto-and-slack --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept away-for-auto-and-slack` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept away-for-auto-and-slack` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue away-for-auto-and-slack` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
