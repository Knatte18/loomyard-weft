# Report: a TypeScript hub's vitest tier runs on the farm

A TypeScript hub's farm toolchain had never run a hub tier: the sandbox hub was unpaired,
and its machine's apt node is not a `node-dist` toolchain.
With the hub paired and fnm's official Node 22 on `PATH`, its vitest tier passed on the farm, 9 of 9.
No code needed changing.

The report is `docs/research/ts-farm-node-toolchain.md`.
This change also lists it in `docs/research/README.md`,
and records in `docs/research/typescript-hub-trial.md` that the study's farm finding was acted on.

What the report finds:

- `lym gate farm pair` needed no step on the farm machine, which already served other hubs of the caller.
- The first `--host farm` call ran nothing, since it reused an earlier local pass; `--no-carry` sent the run.
- The farm already held Node `v22.24.0`, so the send of a Node distribution was not observed.
  The run used a distribution sent earlier, and no log searched records by which listener.
- Narrowed scopes, a failing test and a task worktree's call on the farm were not exercised.

## Merge danger

**Door:** two-way
**Blast radius:** docs
