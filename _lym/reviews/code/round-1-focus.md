---
round: 1
focus:
  - "Migration from a farm that still holds `lymfarm`: trace each entry path (the old running server takes an update; no server runs and the new start script runs; an update or start fails and falls back to the previous binary) through install paths, file names, argument forms (bare `--probe` and `serve` against `farm ...`), and the runner and commands children. Does every path end with a working server and with no operator step beyond those a pairing asks for, including the second and later updates after the first one?"
  - "Version skew between hub, farm and signed release: with one side from before this change and the other after it, do the update, start-script, handoff and release offer/fetch/install exchanges still behave as the record requires? Cover the removed `lymfarm` release part and manifest digest."
  - "Same behaviour, flags and limits as `lymfarm`: what does the farm now inherit by running inside `lym`? Compare package init side effects, the work `main` does ahead of the farm dispatch, linking (static or not) for every way the hub's `lym` can be built, binary size against transfer and time bounds, and the run mode as a PID namespace's init."
  - "Anything that identifies the farm server, its processes or its files by name, path or command line (locks, pid file, handoff, sandbox or memory-cap handling, setup script, shell scripts): does each still match a server installed as `lym` and started as `lym farm serve`, and one left over under the old name?"
  - "Completeness of retiring `cmd/lymfarm`: search the whole tree outside the changed files for build, install, doc, PATTERN and user-facing message references that still describe a separate `lymfarm` program, telling them apart from names kept on purpose, such as the farm user."
  - "Tests and loosened checks: does each declared `Loosened-Check` reason hold, are there undeclared ones, do the edited farm tests still exercise what their names say now that they install the whole `lym`, and is the old-`lymfarm` migration path covered by a test?"
---

Seed focus for round 1, drawn from the decision record's goal and the shape of the committed diff. These are questions to settle, not findings.
