## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - host-wait-sleeps-inside-inflight-mark (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
