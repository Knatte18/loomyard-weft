# Report a TypeScript hub's vitest tier run on the farm

A TypeScript hub's farm toolchain had never run a hub tier:
the sandbox hub was unpaired, and its machine's apt node is not a `node-dist` toolchain.
With the hub paired and fnm's official Node 22 on `PATH`, its vitest tier passed on the farm, 9 of 9.
No code needed changing, so this change is documentation only.

The report is `docs/research/ts-farm-node-toolchain.md`.
`docs/research/README.md` now lists it,
and `docs/research/typescript-hub-trial.md` records that the trial's farm finding was acted on.

What the report finds:

- `lym gate farm pair` needed no step on the farm machine, which already served other hubs of the caller.
- The first `--host farm` call ran nothing, since it reused an earlier local pass; `--no-carry` ran the tier on the farm.

## To check by hand

- The send of a Node distribution to a farm that lacks it is not confirmed
  (`docs/research/ts-farm-node-toolchain.md`).
  The farm already held `v22.24.0`, so the run did not exercise the send, and no log searched shows which listener sent it.
- A narrowed scope, a failing test and a gate call from a task worktree were not run on the farm.
- The refusal of a system node was not run; the report takes it from `internal/farmlisten/node.go`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
