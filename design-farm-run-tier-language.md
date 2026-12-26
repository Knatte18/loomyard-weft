# Send a farm run in its tier's language

`farm-run-tier-language` · Task · feature, gate, farm · draft

Depends on: [`tier-names-its-language`](design-tier-names-its-language.md)

Read `docs/research/hub-several-languages.md` first: task 8 of its list is this task.

- A farm run goes in the language of its tier, with no hand-set name in `gate.farm.toolchains`.
- The packages and toolchains offered are derived from the tiers. A Python tier in a hub whose first language is another gets its wheels.
- An unreadable toolchain keeps only that language's tiers at home, and the kept-off check judges the tier's language.

A farm or caller of an earlier build must keep working with the new one.

Operator decision (2026-12-26): it must hold for any combination of the languages lym supports, more than two in one hub included, whichever of them `gate.scoper` names.
