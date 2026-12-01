# config: non-atomic config write lets a reader load template defaults mid-write

`config-write-non-atomic` · Task · bug, config, gate · running · Code-Burler-Review

Imported from [issue #345](https://github.com/Knatte18/loomyard/issues/345).

**What happened:** a test that sets a `gate.yaml` key and then runs `lym gate test` against a live farm listener failed twice in full gate runs and passed alone and in other runs.
The call ran locally with "no farm is connected to the farm listener".

`configengine.Set` (`internal/configengine/set.go`) writes the config file with `os.WriteFile`, which truncates before it writes, and the loader fills missing keys from the template.
A reader that loads `gate.yaml` mid-write then sees the template value, here the farm off, and the listener drains and is replaced by one the farm has not yet redialled.
`fabric-core-records-guards`'s fixer confirmed the drain by hand on 2026-12-01: truncating the hub's gate file drained a live listener, and the listener reads an empty gate config as `gate.farm.enabled` false.

`7a38ba6ea` (`fabric-core-records-guards`) changed only the test, which now declares its prebuilt tier before the farm connects; `configengine.Set` still writes in place.

**Why it is abnormal:** any process that reads a module config while `lym config` writes it can silently act on template defaults, and any config write can drain a live farm listener.
Other writes in `internal/configengine` use the same call.

**What to do:** write config files atomically (temporary file in the same directory, then rename).
Also have the farm listener treat an empty or unparseable gate config as unreadable and keep its last state.

Provenance: task slug `farm-tier-run`, note `burler-code-r1.md`.
