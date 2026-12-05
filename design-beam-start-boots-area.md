# lym beam start from a host shell boots an area hub through the supervisor

`beam-start-boots-area` · Note · feature, reed, config

Depends on: [`area-enabled-switch`](design-area-enabled-switch.md)

## Seen (orch, 2026-12-05)

`area-enabled-switch` Code-Review F7: with `area.enabled` on, `lym beam start` from a host shell refuses and names `lym area start` and `lym reed attach`, so starting an area hub takes two verbs and a different one than a hub without an area.

## Idea

`lym beam start` from a host shell over a hub whose switch is on starts the area as `lym area start` does and boots the hub through the supervisor, so one verb starts a hub with or without an area.