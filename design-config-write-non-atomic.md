# config: non-atomic config write may let a reader load template defaults mid-write

`config-write-non-atomic` · Note · bug, config

Imported from [issue #345](https://github.com/Knatte18/loomyard/issues/345).

**What happened:** a test that sets a `gate.yaml` key and then runs `lym gate test` against a live farm listener failed twice in full gate runs and passed alone and in other runs.
The call ran locally with "no farm is connected to the farm listener".

The agent inferred this cause from the code and did **not** confirm it:
`configengine.Set` (`internal/configengine/set.go`) writes the config file with `os.WriteFile`, which truncates before it writes, and the loader fills missing keys from the template.
A reader that loads `gate.yaml` mid-write would then see the template value, here the farm off, and the listener would drain and be replaced by one the farm has not yet redialled.

**Why it is abnormal:** if the cause holds, any process that reads a module config while `lym config` writes it can silently act on template defaults.
Other writes in `internal/configengine` use the same call.

**What to do:** write config files atomically (temporary file in the same directory, then rename), and confirm whether that removes the intermittent failure.
If it does not, look at the listener's drain decision on a config change.

Provenance: task slug `farm-tier-run`, note `burler-code-r1.md`.
