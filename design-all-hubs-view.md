# Show every hub on the machine in one view

`all-hubs-view` · Task · enhancement, board, orch

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md)

## Seen

Each hub has its own view, and nothing shows every hub on a machine at once.
`docs/research/harness-gap-survey.md` ranks this gap second, at about 600 to 1,000 lines.

## Idea

One view of every hub on the machine: their running runs, their halts and what waits for the operator.
Reaching hubs on other machines, as through Slack, is out of scope: it is harder, and a later step if at all (operator, 2026-12-14).
