verdict: fixed

## Parent changes

## Fixes

- `b2e0d660d` — `TestOverview_RealFilePassesCheck` failed because the task's rewrite of the `PATTERN-closed-area` entry in `PATTERN.md` ran 297 characters of rule text against the 280 cap; the entry now reads "lym builds and applies no Landlock or seccomp, tenter confines", which keeps its meaning and fits the cap. `lym gate test --tier 2 ./internal/pattern` passes, 70 of 70.
