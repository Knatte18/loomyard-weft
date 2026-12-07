# TypeScript support in lym through the language table

`typescript-support` · Task · sketch, gate, farm, quarry · starting · Worktree-Create

Decision record: [Sketch](decision-typescript-support.md)

## Seen (operator, 2026-12-06)

The operator wants TypeScript as a lym language.
The language table makes a language one row when its kinds already exist; each new kind (red-first, toolchain, dependency, plan) is code.

## Idea

List which of TypeScript's kinds lym already has and which are new (a Node toolchain, a lockfile dependency kind, a test runner and its counter, a quarry glyph alphabet), and size the work from that.
The uv-python toolchain, uv.lock wheels and `docs/python-hub.md` from `python-farm` are the model to start from.

## Quarry

Quarry built the TypeScript glyph alphabet in its `ts-alphabet` project (on quarry main from 2ead2d3 to 548bf08, 2026-12-07).
Quarry tags it v0.6.0 after its real-checkout round trip passes; lym then bumps its quarry pin from v0.5.0.
The motif needs no tag; the first part raddle files bumps the pin once the tag exists.

## Operator decisions (2026-12-07)

- Run this as a motif now. It no longer waits for the Python farm trial, which waits for the farm.
- TypeScript is not urgent.
- After Python, adding TypeScript must be far less work: mostly a language table row and quarry's alphabet.
  Discussion lists every place where TypeScript needs code beyond new kinds and its table row,
  and treats each such place as a defect in the language table, fixed so the next language needs no such code.
