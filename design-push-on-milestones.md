# Push on milestones with a max-age fallback

`push-on-milestones` · Note · enhancement, fabric

Depends on: [`push-per-hub`](design-push-per-hub.md)

## What was seen (operator, via norce:orch on OSL-1046, 2026-12-09)

NORCE's gateway flags GitHub traffic from OSL-1046 as a brute-force attack and asks for fewer connections.
Pushes go out on a timer (`fabric.push_interval_s`), whether or not anything another machine needs has changed.

## Idea

- Push on the events that matter instead of a timer: a row ends, a run lands, a run stops or is taken over, the board changes.
- A max-age fallback, about 10 minutes, pushes owed work at the latest then,
  so work inside a long row such as Weave never sits only local for an hour.
- A milestone or the fallback triggers one hub-wide push round, the round `push-per-hub` builds.
- Landings and board changes, which other machines need, still go out at once.
- A test shows a row's end triggering a round and the fallback pushing work in a row that has not ended.
