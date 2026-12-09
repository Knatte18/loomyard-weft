# Machine-wide backoff per host on network failures

`push-host-backoff` · Note · enhancement, fabric

Depends on: [`push-per-hub`](design-push-per-hub.md)

## What was seen (operator, via norce:orch on OSL-1046, 2026-12-09)

An owed push backs off per target today, 60 s doubling to 300 s, so every branch and hub retries on its own.
On OSL-1046, 2026-12-01 13:15 to 13:18 saw 8 failures in 3 minutes, `Connection reset by peer` against github.com,
most likely several branches each retrying on its own.
NORCE's gateway flags that traffic as a brute-force attack, and every retry from any branch feeds it.

## Idea

- A network failure against a host (connection reset, timeout, host unreachable) makes every pusher and git network call
  on the machine to that host wait, across every hub.
- The machine-wide wait starts longer, about 2 minutes, and doubles on each further network failure; a success clears it.
- A refused push, where the host answered, keeps its per-branch backoff.
- A test shows one network failure holding back another hub's push to the same host until the wait ends.
