# Make away a per-orch state that both the orch and Slack follow

Whether the operator is away was one presence record per machine, read only for Slack's sake.
Writing to one orch in Slack made the operator away from every orch,
an orch went on asking an absent operator questions it could settle,
and every turn's final reply went to Slack, which buried the knock-offs.

Away is now a state of each orch, kept in the hub's `.lym/slack/away.json`, and it needs no Slack setup.
The machine's presence record is no longer read, so every orch starts as present.

## What sets away

- The `away` toggle, `lym slack away` and `lym slack back` change it for the worktree's orch;
  `lym away` and `lym back` in an orch's Slack channel change it for that orch.
  A change made this way sends that orch one `[slack relay]` mail.
- The operator's Slack message to an orch makes them away from it,
  and a line they type in its pane ends that, both without a mail.
  A Slack message written before they came back changes nothing.

## What the orch and Slack do

- While away, each turn started by something other than the operator, such as mail, carries one line saying so.
  It wakes no idle orch.
- The pointer read after a start, restart, compaction, distill or refresh states away or present.
- The orch role says an away orch asks nothing it may settle itself, and gives one overview when the operator is back.
  It applies at both `halts` and `full`, and widens no right: an `operator` step stays the operator's.
- While away with the orch's `slack` button on, the answer to the operator's Slack message is the only turn reply
  the hook posts; knock-offs and reminders reach Slack as before.
  The hook finds that message in creel's log and records its id, so no later turn answers it again.
- Each dobby's reminders follow the away state of its own orch.
  The prime's dobby restarts the relay while any orch with its button on is away.

## Other changes

- The bar shows `RC`, `slack`, `auto`, `away`, in that order.
  One `auto` toggle replaces the `halts` and `full` buttons: red at `full`, unlit at `halts`.
  The click names the target level, so a second click before the redraw does not switch back.
  A session whose orch has no button, such as a task's, no longer draws an `away` toggle.
- `lym slack stop` changes no away state.
  It records the stop, so the relay stays down until a start that is not gated on away, such as `lym slack start`.
- `lym slack away` records the state before it starts the relay, so a relay failure leaves the operator away.
- `lym slack status` reports `away`, the list of orchs, in place of `presence`.
- The `UserPromptSubmit` hook now passes the turn hook's standard output to the session.
  `lym slack hook` prints only hook output there, and recognises the launch's own lines as not typed by the operator.

## To check

- An orch session launched before this change keeps hook settings that discard the hook's output.
  Restart it before expecting the per-turn line.
- By hand, on a live hub: click `auto` and `away` on the bar,
  and message an away orch in Slack to see that only its answer comes back.
- By hand, let a role pointer's inject expire and change the away state before it is sent again:
  it should state the new state (`stepOutcome` in `internal/orchengine/watcher.go`).

## Known limits

- A slash command typed in an orch's pane does not end the away,
  since the prompt hook cannot tell the operator's from one typed by lym or by `lym creel inject`.
- An orch's away state is dropped only when the relay retires the orch (`retire` in `internal/slackengine/keeper.go`),
  so a beam removed on a hub without Slack leaves it behind, and a new beam of the same name starts as away.
  Check by hand that this is acceptable.
- If the hook cannot read creel's log, or a turn ends without a `Stop` hook,
  the operator's message stays unanswered on record and a later turn's reply can be posted as its answer.

## Merge danger

**Door:** two-way
**Blast radius:** orch
