# Test-first per language, and add a language to a hub

`second-language-setup` · Task · feature, gate, config, docs · draft

Depends on: [`gate-scope-per-language`](design-gate-scope-per-language.md)

Read `docs/research/hub-several-languages.md` first: tasks 7 and 10 of its list are this task.

- The test-first check runs once per language of the changed tests. Today a fix tested in the hub's second language counts as having no test.
- A preset can add a language to a hub that already has one, as new tiers with their own `scoper` and `build`, and leaves the first language's settings as they are. Today a second preset overwrites them.
- `docs/languages.md` says how to set up a hub of two languages, in separate folders and mixed in one.

Operator decision (2026-12-26): it must hold for any combination of the languages lym supports, more than two in one hub included, whichever of them `gate.scoper` names.
