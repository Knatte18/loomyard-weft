# Label tenter starts so budget alerts name them and stay in their hub

Hubs on the shipped agent policy share one tenter events file, `~/.local/state/tenter/lym-agent-events.jsonl`.
Every hub's prime dobby therefore alerted its own orchestrating session on every hub's budget events,
and an alert could not say which strand, run or hub the start belonged to.

tenter v0.17.0 adds `tenter run --label <text>`, which is written into every event of a start.
This change bumps the pin from v0.16.0 and uses the label:

- In a hub, a session launched or revived in a strand's pane is labelled `<hub>/<strand>`.
  A code run and an operator's `lym claude` session are labelled `<hub>/<worktree directory>`.
- A prime dobby passes over budget events whose label names another hub.
- An alert for a labelled start names its start id, its strand or worktree, its hub and the events file.

## Design notes

- A pane line takes the strand name from `${LYM_STRAND_NAME}` in the pane's shell,
  because the name is formed only once the pane exists.
  If the hub name takes half of tenter's 256-byte label limit or more, the line carries `<hub>/<worktree directory>`.
- A label written out in full loses control characters and invalid UTF-8, and is cut to the limit.
  The strand name a pane's shell expands is neither cleaned nor cut.
- `Unwrap` reads past `--label`, so a stored resume line is still recognised as wrapped.
- Starts outside every hub and host git children are not labelled.
  The host git policy gives those children no network access and names no events file, so they write no budget events.

## To check by hand

- A budget event with no label, such as one from an older lym or another caller, still alerts every hub's prime,
  saying the start may be another hub's (`foreign` in `internal/dobbyengine/tenterbudget.go`).
  Its hub cannot be told, and dropping it would hide a spent budget.

## Merge danger

**Door:** one-way
**Blast radius:** shuttle

Resume lines stored after this change hold `--label`.
An older lym does not read past it, so after a revert or downgrade a revival would wrap such a line a second time.
