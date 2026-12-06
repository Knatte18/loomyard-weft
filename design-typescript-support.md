# TypeScript support in lym through the language table

`typescript-support` · Note · feature, gate, farm, quarry

## Seen (operator, 2026-12-06)

The operator wants to try TypeScript as a lym language later, once Python is done.
The language table makes a language one row when its kinds already exist; each new kind (red-first, toolchain, dependency, plan) is code.

## Idea

Once Python lands, list which of TypeScript`s kinds lym already has and which are new (a Node toolchain, a lockfile dependency kind, a test runner and its counter, a quarry glyph alphabet), and size the work from that.

## Update (tidy, 2026-12-06)

`python-farm` has landed: the uv-python toolchain, uv.lock wheels and `docs/python-hub.md` are built.
The sizing above can start from them.

## Operator decision (2026-12-06)

The quarry TypeScript glyph alphabet starts now: the ly orch asked quarry's orch to build it, as quarry built the Python one.
Quarry filed and released its motif task `ts-glyphs` (2026-12-06), carrying lym's Python needs;
its Discussion settles the extensions and the module unit's name, and quarry posts again once it lands and is tagged after v0.5.0.
