# A config write can drain a live farm listener

`config-write-drains-farm` · Note · bug, config, gate

## Seen (2026-12-01)

`fabric-core-records-guards`'s fixer found that `configengine.Set` truncates a config file and rewrites it in place.
The gate farm listener reads an empty gate config as `gate.farm.enabled` false and drains itself: truncating the hub's gate file by hand drained a live listener.
So any config write can drain a live listener when the listener reads the file mid-write.

## Idea

Write config files atomically (temp file in the same directory, then rename), or have the listener treat an empty or unparseable gate config as unreadable and keep its last state.
