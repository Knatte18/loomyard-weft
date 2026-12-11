# Alert on tenter budgets and keep tented mail from untented sessions

A tented session reaches the network only through tenter's proxy, but three ways out stayed open or unwatched:
the proxy's budget events went unread, an orch's text reached Slack word for word with no limit on how much,
and a tented agent could post creel mail to an unconfined one and have it send the code out.
This change closes those, and documents the tent's exits as a whole.

## What changes

- **Budget alerts (dobby).** While `shuttle.tenting` is on, the prime's dobby reads the events file the hub's tenter policy names under `network.proxy.events`, at most once every ten seconds.
  Each `budget` event sends one line to the orch through the dobby's notice seam and, while the orch's slack button is on, one line to the hub's Slack program.
  The line names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it, and the event's time.
  The host is text the tented program chose, so it loses its control characters and is cut to 253 bytes.
  `session_bytes` and `daily_bytes` send a line per event; `host_bytes` and `new_hosts` send at most one line per kind a UTC day per destination,
  count the rest in the dobby's log, and name that count in the kind's next line.
  Each destination keeps its own offset in the dobby's state record, advanced only past what it got, so a failed Slack send is retried without a second orch line.
  The first read, and one after the events path changes, start at the file's end; a shorter file is read from its start; a last line without its newline waits.
  `tenting.EventsPath` reads the events path from `_tenter/grants.yaml`, with an opening `~` as the user's home.
- **Tented senders (creel).** The daemon stamps each request's sender with whether it runs inside a tent:
  a process in another network namespace than the daemon (read from `/proc/<pid>/ns/net` beside `SO_PEERCRED`) is tented,
  a strand is also tented while its hub's switch is on,
  and a program-signed or EXTERNAL sender in a strand's pane is tented when that pane's last launch was.
  What cannot be read counts as tented; off Linux nothing is.
  A receiver strand is tented when its session's last launch record says so (an orch through the run directory its orch state names); an unreadable record counts as untented.
  The new `creelengine.Tenting` seam carries what the engine cannot import, and `internal/creelcli` implements it over the shuttle config, run records and orch state.
- **No mail from tented to untented.** In one hub a post or reply from a tented sender to an untented strand is refused, naming the relaunch under tenter as the way forward; mail to one of the hub's programs is outside the rule.
  Across hubs the outbound message carries the sender's tenting, which the confirm checks with the rest of the tuple;
  the receiving daemon journals such mail as a drop and answers `tented-receiver`, and the sending daemon posts the refusal back to its sender from `<shortname>:CREEL` with the same way forward.
  Across machines the bridge envelope ends with `tented=1`, and the receiving creel drops tented mail to an untented orch and journals the drop.
- **Revival records tenting.** `RevivalWrap` now writes `RunState.Tented` in the run record its strand GUID finds: true when it wraps the line in tenter, false when the session starts without it.
  A failed write fails the revival when the session starts untented, since a stale `tented: true` would let tented mail reach an unconfined session.
- **Slack budget.** A tented sender's posts to `<shortname>:SLACK` and to `<machine>::<name>` spend `creel.tented_slack_daily_bytes` (new key, default 1048576, confinement category), counted per hub and UTC day in a record under the per-user state directory, outside every tent.
  A post that would pass it is refused and counts nothing; the day's first refusal matches `ErrTentedSlackBudget`, each later one `ErrTentedSlackBudgetRepeat`.
  The orch's turn-end reply hook warns once a day on the first and drops the rest silently.
- **Docs and PATTERN.** `docs/overview.md`'s tenting passage links `docs/tenter-network.md`, and the board intake, landing, githubclient, creel, dobby and selfreport rows state their behaviour inside a tent; `docs/slack-app.md` names the credential directory.
  `PATTERN-tent-exits` is new with its background file, and `PATTERN-agent-addressing` gains "never tented to untented".

## Design decisions

- The once-a-day warning keys off the daemon's budget record rather than a record of the hook's own: the hook runs inside the tent and must not keep state a tented process can reset.
- While the orch's slack button is off, the Slack cursor passes over budget events, so turning the button on sends no backlog.
- An older build on another machine refuses an envelope that ends with `tented=1`, so tented mail fails closed there instead of being delivered.
- The receiver rows for revival live in `internal/shuttleengine`'s revival test, since the engine reads a receiver's launch only through the seam and cannot import shuttle.
- The namespace read is pinned by a tier-1 test that starts its peer in a user and network namespace of its own, the clone tenter makes, rather than through a real tenter start, which needs an operator-approved policy.

## Tests

- `internal/dobbyengine/tenterbudget_test.go`: the first read at the end, one orch and one Slack line per event, offsets across a restart, a failed Slack send retried alone, the button off, the daily cap of the host kinds with the next day's count, a second start's `session_bytes`, and the 253-byte cut.
- `internal/tenting`: `TestEventsPath`.
- `internal/creelengine/tenting_test.go`: same-hub refusals through the daemon (tented hub, unreadable switch, a program claim from a tented orch's pane, a program in no pane delivered), store-level rows (tented EXTERNAL, a hub program, replies, an unreadable receiver record), the cross-hub refusal with its post-back, the cross-machine drop, and the Slack budget with who counts.
- `internal/creelengine/peer_netns_linux_test.go` (tier 1): a process in its own network namespace reads as another.
- `internal/shuttleengine`, `internal/slackengine`, `internal/slackcli`, `internal/creelconfig`, `internal/creelcli`: rows for the revival record, the envelope field, the hook's budget action, the new key and the orch seam.

## Open risks

- A budget event carries tenter's start id and no session name, so an alert cannot name the strand that spent the budget.

## Merge danger

**Door:** one-way
**Blast radius:** creel
