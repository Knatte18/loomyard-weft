# Let a hub's runs write its own sandbox hubs' config and board

`sandbox-hub-writes-from-runs` · Task · feature, board, config · running · Code-Burler-Review

## Seen

lym refuses a run session writing hub-wide config or creating tasks on another hub.
loomyard owns its sandbox hubs `lyt`, `cs` and `sbone`, and its runs should change their config, `_tenter/` policy and board themselves (operator, 2026-12-13);
today only the orch can.

## Idea

A hub names the sandbox hubs it owns in its config, and lym lets that hub's run sessions make those writes on them,
still refusing them on every other hub.
