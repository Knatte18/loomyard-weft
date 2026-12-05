# lym config --set key="" stores two quote characters instead of an empty value

`config-set-empty-string-quotes` · Task · bug, cli · running · Code-Burler-Review

## Seen (orch, 2026-12-05)

`lym config profiles --set 'lean.jacquard.jacquard.plan.lenses=""'` stored the value as the two-character string `""`, which `--resolved` shows as `lenses: '""'`.
`--set lean.jacquard.jacquard.plan.lenses=` stored the empty value.

## Idea

Read `=""` as the empty string, or refuse it naming `key=` as the way to set an empty value.