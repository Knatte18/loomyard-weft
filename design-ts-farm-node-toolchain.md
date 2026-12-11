# Run a TypeScript hub's vitest tiers on the farm

`ts-farm-node-toolchain` · Note · enhancement, gate, farm

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

With `gate.farm.enabled` true and `gate.farm.toolchains` [typescript], every tier run was placed local with cause `gate.farm.listen is empty`:
a new hub needs `lym gate farm pair` by hand.
Pairing alone would not do: by `internal/farmlisten/node.go`, a node under `/usr` or `/usr/local` is refused as no node-dist toolchain,
and node on neve was the apt package's `/usr/bin/node`.
So the typescript farm toolchain has never run a hub tier.

## Machine setup (operator, 2026-12-11)

fnm installs Node 22 on neve as its default,
and `~/.profile` puts `~/.local/share/fnm/aliases/default/bin` first on PATH from the next login.
The apt node stays as a fallback.

## Idea

Run a TypeScript hub's vitest tiers on the farm: pair the hub, confirm the node-dist toolchain is sent, and run one tier there.
Fix what that run shows lym lacks.

## Scope

Unit-test tiers only. GUI testing, such as browser tests, is out of scope:
lym does not support it, a stated limitation (operator, 2026-12-11).
