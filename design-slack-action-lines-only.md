# Slack carries only lines that ask the operator to act, never release or other status lines

`slack-action-lines-only` · Task · enhancement, orch, slack, stencil · starting · Worktree-Create

Depends on: [`full-knock-off`](design-full-knock-off.md)

## Seen (operator, 2026-12-05)

Under full autonomy the orch posts every release line to Slack, opening `[operator] released`, and the relay forwards every orch reply that opens `[operator]`.
The operator's phone gets far too much: Slack is to carry only what asks the operator to act.

## Decision

- Slack gets a severe halt (a knock-off), a held run, a split ready and a merge ready, and nothing else.
- The released line, and any other status line, is reported in the orch's pane only: it never opens `[operator]` and is never posted to `<shortname>:SLACK`.
- Change the orch's autonomy and triage texts (Releasing notes, Reaching Slack, the full-stamped triage steps) and any stencil or doc that tells the orch to post a released line, and keep the relay's `[operator]` filter for the action lines.
- Remove the matching section of the loomyard hub's orch rules (heddle `orch-rules`) once this lands.