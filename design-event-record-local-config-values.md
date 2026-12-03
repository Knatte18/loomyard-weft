# Hub event record pushes local config values to Bolt

`event-record-local-config-values` · Task · bug, config, report · running · Code-Burler-Review

## Seen (2026-12-03, board tidy after hub-event-writers' landing)

`hub-event-writers` (`4cbbdb61b`) records config writes as hub events in `_lym/events/hub-events.jsonl` in Bolt,
and its commit says values from the machine and local layers now reach that record.
Bolt is pushed to `Knatte18/loomyard-weft`, a public GitHub repository,
and the local layer is the untracked one, where a value meant to stay on one machine lives.
The record holds no config event yet.

## Idea

Record a config write from the machine or local layer without its value, naming only the module, key and layer,
so nothing the local layer keeps off git reaches a pushed record.
