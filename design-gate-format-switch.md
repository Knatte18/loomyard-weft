# Let a hub turn the source format step off with gate.format

`gate-format-switch` · Task · enhancement, gate, config, docs · running · Code-Burler-Review

lym formats the source files a task branch changed before each verify gate and once a build row is done (`internal/sourceformat`).
Not every user wants that, so a hub can turn it off (operator, 2026-12-13).

## Design

- A boolean `gate.format`, on by default, read through the layered config like every other `gate` key.
- Off, the format step neither runs before a verify gate nor after a build row, and writes no formatting commit;
  everything else about the gates stays as it is.
- `lym loom fmt`, which formats named Go files on demand, works whatever the key says.
- `lym config gate` lists and documents the key, and `docs/languages.md` and the gate docs name it where they describe the step.

A per-language skip list is out of scope.
