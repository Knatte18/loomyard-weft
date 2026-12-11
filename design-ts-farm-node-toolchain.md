# A TypeScript tier cannot reach a farm from neve: system node, no pairing

`ts-farm-node-toolchain` · Note · enhancement, gate, farm

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

With gate.farm.enabled true and gate.farm.toolchains [typescript], every tier run was placed local with cause `gate.farm.listen is empty`: a new hub needs `lym gate farm pair` by hand. By internal/farmlisten/node.go (read, not run), pairing alone would not do: node on neve is /usr/bin/node, and a node under /usr is refused as no node-dist toolchain. So the typescript farm toolchain has still never run a hub tier. It needs an official Node tarball (or nvm or fnm) first on PATH where gate calls run, then a paired hub and one tier run on the farm.