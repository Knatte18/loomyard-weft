# Push on milestones, and back off per host across the machine

`push-fewer-connections` · Task · enhancement, fabric · running · Code-Burler-Review

## What was seen (operator, via norce:orch on OSL-1046, 2026-12-09)

NORCE's gateway flags GitHub traffic from OSL-1046 as a brute-force attack and asks for fewer connections.
Pushes go out on a timer (`fabric.push_interval_s`), whether or not anything another machine needs has changed.
An owed push also backs off per target, 60 s doubling to 300 s, so every branch and hub retries on its own:
on OSL-1046, 2026-12-01 13:15 to 13:18 saw 8 failures in 3 minutes, `Connection reset by peer` against github.com.

## Push on milestones

- Push on the events that matter instead of a timer: a row ends, a run lands, a run stops or is taken over, the board changes.
- A max-age fallback, about 10 minutes, pushes owed work at the latest then,
  so work inside a long row such as Weave never sits only local for an hour.
- A milestone or the fallback triggers one hub-wide push round, the round `push-per-hub` built.
- Landings and board changes, which other machines need, still go out at once.
- A test shows a row's end triggering a round and the fallback pushing work in a row that has not ended.

## Machine-wide backoff per host

- A network failure against a host (connection reset, timeout, host unreachable) makes every pusher and git network call
  on the machine to that host wait, across every hub.
- The machine-wide wait starts longer, about 2 minutes, and doubles on each further network failure; a success clears it.
- A refused push, where the host answered, keeps its per-branch backoff.
- A test shows one network failure holding back another hub's push to the same host until the wait ends.
