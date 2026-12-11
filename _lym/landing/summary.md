# Report the trial of a TypeScript hub

Adds `docs/research/typescript-hub-trial.md` and its index entry, under a new `languages` topic. No code changes.

The study records one small feature change run end to end on a new hub over a TypeScript and vitest repository.
It landed without a halt: the writer's test run was narrowed to the new test file, and the landing run covered the whole suite.

The gaps it records:

- a fresh worktree has no `node_modules`, so `npx tsc` downloaded and ran an unrelated registry package;
- vitest runs print Go-specific notices;
- no TypeScript tests ran on a farm, as the hub was unpaired and the system Node is not a toolchain a farm accepts;
- no TypeScript agent skills exist;
- hub settings are typed by hand, and a few setup messages are misleading or refuse expected input.

Red-first and drift were not exercised.
The report lists each finding with the slug it is filed under.

## Design decisions

- The hub clone, its configuration and the start of the run were done from the hub's orchestrating session,
  because the session writing the report is refused those commands.

## Merge danger

**Door:** two-way
**Blast radius:** docs
