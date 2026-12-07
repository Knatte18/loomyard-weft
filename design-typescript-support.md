# TypeScript support in lym through the language table

`typescript-support` · Note · feature, gate, farm, quarry

Depends on: [`python-glyph-chain-test`](design-python-glyph-chain-test.md), [`py-planglyph-methods`](design-py-planglyph-methods.md), [`py-module-scope-as-path`](design-py-module-scope-as-path.md), [`pyt-tapestry-trial`](design-pyt-tapestry-trial.md)

## Seen (operator, 2026-12-06)

The operator wants to try TypeScript as a lym language later, once Python is done.
The language table makes a language one row when its kinds already exist; each new kind (red-first, toolchain, dependency, plan) is code.

## Idea

List which of TypeScript's kinds lym already has and which are new (a Node toolchain, a lockfile dependency kind, a test runner and its counter, a quarry glyph alphabet), and size the work from that.
The uv-python toolchain, uv.lock wheels and `docs/python-hub.md` from `python-farm` are the model to start from.

## Quarry

Quarry built the TypeScript glyph alphabet in its `ts-alphabet` project (landed on quarry main 2ead2d3, 2026-12-07).
Quarry tags it v0.6.0 after its real-checkout round trip passes; lym then bumps its quarry pin from v0.5.0.

## Operator decision (2026-12-07)

TypeScript waits until Python is fully supported and tested in lym: the Python fixes in the `python` project must land first,
and the Python glyph chain must have been exercised end to end.
Then this note becomes a motif task, since the work is expected to split into several tasks.
