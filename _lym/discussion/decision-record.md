## Goal

```markdown
## What is wrong today

- `away` belongs to Slack alone: `lym slack away` starts from Slack's setup, and the presence is read for Slack's sake only.
- An orch at `full` puts the same questions to an operator who is away as to one who is present, and the work waits on the answer.
- The presence is one record for the machine, so writing to one orch in Slack makes the operator away for every orch.
- While away, the final reply of every turn goes to Slack, so knock-offs drown in status text.
- `WithPresence` in `internal/orchengine/prompt.go` adds a line only while away, and the line speaks only of Slack.
- The bar draws `slack`, `RC`, `away`, then `auto halts full`.

## The controls

Four separate controls, drawn on the status bar in this order: `RC`, `slack`, `auto halts full`, `away`.

- **RC** is unchanged.
- **slack**, per orch as today: whether the orch has a Slack channel.
- **auto**, per worktree as today: `halts` or `full`.
- **away** becomes per orch, as the slack button is: whether the operator is there for that orch.
  It works on a hub with no Slack setup.
  A session whose orch has no button, such as a task's, draws no away toggle.

## What sets and ends away

- The away toggle, `lym slack away` and `lym slack back` change it for the orch of that worktree.
- `lym away` and `lym back`, written in an orch's Slack channel, change it for that orch.
- A message the operator writes to an orch in Slack makes that orch away.
- A line the operator types in an orch's pane ends away for that orch.
- No change for one orch changes or tells another.
- The machine's old presence record is dropped, and every orch starts as present.
  The dobby's Slack reminders and the relay's start read the away state of the orch they concern;
  what a hub's relay needs is whether any of its orchs with the slack button on is away.

## What the orch is told

An earlier version told every running orch on the machine of each change, idle ones too, and the operator found it very noisy.

- A press of the toggle, or the verb, sends one message to that orch alone, for away and for back.
- A change made by the operator's own text sends no message of its own: the orch learns of it together with that text.
- While away, each turn that starts for another reason, such as mail, carries one line:
  `operator is away since <time>: ask nothing you may settle yourself`.
  The line follows a turn that starts anyway and never wakes an idle orch.
  The orch's prompt hook, `lym slack hook`, already runs on those lines, but its output is discarded today.
- After a start, a restart, a compact, a distill and a refresh, lym always states the current state, away or present,
  since a summary may hold an old one.

## What away changes

| | Present | Away |
| --- | --- | --- |
| `full` | The orch may ask in its pane. | The orch asks nothing it may settle itself. |
| `halts` | As today. | Nothing but Slack changes: what waits for the operator still waits. |
| slack on | Knock-offs go to Slack, as today. | Slack gets knock-offs, their reminders and the answers to what the operator asks there. No other turn's reply goes. |

At `full` while away:

- The orch takes the option it would recommend and notes the choice and why.
  This holds for a question it has already asked and that stands unanswered.
- Away widens no right: a row of the autonomy table that reads `operator` stays the operator's and becomes a knock-off.
- When the operator is back, the orch answers what they wrote first.
  Then it gives one overview, its own choices first, then what waits for the operator.
  It leaves the overview out when there is nothing to tell.

The orch role and its Slack file hold these rules for the agent, each stated once.
No text ties away to night or to a time of day.
`docs/overview.md` says `full` is for an operator who is away; correct it, since the level and the presence are now separate.

## Tests

Extend the existing flows of `internal/slackcli`, `internal/slackengine`, `internal/orchengine` and `internal/reedengine`.
They must show that:

- away on one orch leaves another orch of the same hub, and one of another hub, present and without a message;
- mail to an away orch carries the line, and an idle orch gets no turn from it;
- each of start, restart, compact, distill and refresh states the state, both away and present;
- only the answer to the operator's Slack message goes to Slack while away, not the reply of a turn other mail started;
- the toggle works with no Slack setup.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-23): One auto button in place of halts and full

Decision: The status bar draws one button labelled auto in place of the label auto and the two buttons halts and full. It is lit red while the orch's beam.autonomy level is full and unlit while it is halts, and one click switches between the two levels. The toggles stand in the order RC, slack, auto, away, each one on/off button. The levels keep the names halts and full in config, verbs and docs, and a session whose orch has no autonomy level draws no auto button, as today.

Rationale: The operator decided on 2026-12-23: auto has only two states now, so it can be one button as slack is, and the four toggles then work alike.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F3 (class decision, severity LOW, open in rounds 2)
  - stored-pointer-stale-away-state (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-719193 -->
- Ruled by arbiter on 2026-12-23, on finding F7, at round 1 at Code-Bouncer of run away-for-auto-and-slack: Accept the gap and document it, changing no behaviour: a slash command typed in an orch's pane does not end the away, because the prompt hook cannot tell the operator's from one typed by lym or by \`lym creel inject\`. State this in the help of \`lym slack\` and \`lym slack back\`, in the slack entry of docs/overview.md and under Known limits of the change description; the help of \`lym slack hook\` already lists a slash command among the prompts that do not end it, so only add the reason there if it reads better.
<!-- /lym:ruling arbiter-r1-719193 -->

<!-- lym:ruling arbiter-r1-cdb244 -->
- Ruled by arbiter on 2026-12-23, on finding F8, at round 1 at Code-Bouncer of run away-for-auto-and-slack: Accept the gap as Known limits of the change description already states it: a beam removed without the relay retiring its orch leaves its away state behind. Build no removal at the beam's teardown; this leaves the fixer no work.
<!-- /lym:ruling arbiter-r1-cdb244 -->

<!-- lym:ruling arbiter-r2-882983 -->
- Ruled by arbiter on 2026-12-23, on finding F3, at round 2 at Code-Bouncer of run away-for-auto-and-slack: Accept the gap, as the round 1 ruling on the same finding (then F8) does and Known limits of the change description states: a beam removed without the relay retiring its orch leaves its away state behind. Build no removal at the beam's teardown; this leaves no fixer work.
<!-- /lym:ruling arbiter-r2-882983 -->
