# Choose the tests of a change per language

`gate-scope-per-language` · Task · feature, gate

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

Operator decision (2026-12-26): it must hold for any combination of languages, more than two in one hub included, whichever of them `gate.scoper` names, and for every language lym is extended with later. Read the languages and what differs between them from the language table in `internal/langtable`, and name no language in the code that chooses between them, so that a new language works beside the others once its row and its own scope derivation exist. Prove it with a test that goes over every row of the table, so a new row is covered with no edit.
