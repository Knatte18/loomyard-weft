# Reflection report: farm-tier-run

## Filed

- https://github.com/Knatte18/loomyard/issues/345: non-atomic config write (`burler-code-r1.md`; the cause is inferred, not confirmed).
- https://github.com/Knatte18/loomyard/issues/346: red-check names no restore method (`burler-code-r2.md`).
- https://github.com/Knatte18/loomyard/issues/347: memory guard kill line does not attribute the memory (`weaver-07-farmserve-runs-a1.md`, `burler-code-r2.md`).
- https://github.com/Knatte18/loomyard/issues/348: card gate misses a landing-only guard (`weaver-07-farmserve-runs-a1.md`).

## Dropped

- `burler-code-r1.md`, `.test` shell copies left running by the red-check:
  the memory guard and watchdog rows are the task's own tests, and they now kill what they leave.
