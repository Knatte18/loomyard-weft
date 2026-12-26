# Choose the tests of a change per language

`gate-scope-per-language` · Task · feature, gate · draft

Depends on: [`tier-names-its-language`](design-tier-names-its-language.md)

Read `docs/research/hub-several-languages.md` first: tasks 1, 3 and 5 of its list are this task.

- Derive one scope per language of the listed tiers, and hand each tier only its own language's targets.
- Follow the study's five rules for each changed file, in order. The operator chose on 2026-12-26 that a source file of another hub language is skipped before landing.
- A tier may declare further input files, for what no import shows. A change to one runs the tier whole.
- `lacksCode` and the card seeds are judged per tier.
- A tier that names no scoper, but whose counter belongs to another language than `gate.scoper`, runs whole.
  Today a pytest tier in a Go hub is given Go directories and passes with no test run. The study's trial shows the case; prove it closed for Go with Python and for C# with Python.
- The Go extras of `internal/gatecli`, such as the guard tests, `//lym:only` and the comment lint, are on when any tier is Go, and act on Go tiers only.

Landing still runs every tier whole.

Operator decision (2026-12-26): it must hold for any combination of the languages lym supports, more than two in one hub included, whichever of them `gate.scoper` names.
