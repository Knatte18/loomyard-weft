# lym report digest: a span of the hub event record, summarized by entry

`lym report digest` reads the hub's event record and the board and prints a short summary of a span, grouped by entry,
so an operator coming back reads one summary instead of a time-ordered dump.

## What changes

- New verb `lym report digest [--since <time|duration>] [--format json|markdown]`, registered in `internal/reportcli/cli.go`.
  `--since` takes an RFC 3339 time or a positive duration back from now, such as `8h`, and defaults to `12h`.
  It runs from the hub's prime worktree only, as the other report verbs do, and writes nothing.
- Each entry's group lists:
  - what landed: its landing events;
  - what runs or stands halted: its halt and severe-post events, and the state and row the board shows for its run now;
  - what was chosen and why: its settle and triage events and every other event that carries a why;
  - what waits for the operator: the latest Slack post of each wait (`[operator] severe halt`, `held`, `merge ready`, `split ready`)
    while the entry is still on the board and not done.
  Every other event of the group is counted, not listed.
- An entry the board shows a run for gets a group even when the span holds no event for it.
- Events that concern no entry, such as config changes, form a group of their own.
- When the span opens before the record's earliest event, as it does once the span is older than `report.event_retention_days`,
  the digest shows what the record holds and says where it starts; an empty record says so.
- `internal/hubevents` gains the kind names of run starts, landings, halts, chases, severe posts, intake starts and conclusions,
  triage, settled stops, config changes and Slack posts.

## Design decisions

- The kind block in `internal/hubevents/event.go` is fixed text that the change wiring the writers of those events adds identically,
  so either change can merge first and the other merges cleanly.
  This change writes no event of the new kinds; until their writers land, the digest shows the board writes, intake and replay events the record holds today.
- `reportengine.ComputeDigest` is pure over the span `hubevents.ReadSpan` returns and the board's entries,
  which `reportengine.BoardTasks` reads at the board branch's tip.
- An event that names only a handle is matched to its entry through the board.
  One whose slug the board no longer holds keeps a group with no title, and its waits are dropped as no longer open.
- A wait is classified from the post's opening words, the form the operator posts already use; a repeated post of the same wait keeps only the latest.
- `--format` defaults to `json`, as for every other report verb; `markdown` prints the summary for reading.
- Tests: a reportengine test renders a digest from a fixture record and board, grouped by entry with landed, halted, chosen-and-why and waiting parts,
  plus the note when the span predates the record and when the record is empty.
  A reportcli test covers the `--since` forms, and the flag refusal table gains the digest's rows.

## Merge danger

**Door:** two-way
**Blast radius:** report
