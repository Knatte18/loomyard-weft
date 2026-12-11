# Report the trial of a TypeScript hub

Adds `docs/research/typescript-hub-trial.md` and its index entry, under a new `languages` topic.
No code changes.

The study records what is missing for TypeScript repositories, from one small feature run end to end
on a new hub over a TypeScript and vitest project.
The run landed without a halt: the first test run on the change was narrowed to the new test file,
and the landing run covered the whole suite.

The gaps it records:

- a fresh worktree has no `node_modules`, so `npx tsc` downloaded and ran an unrelated registry package;
- vitest runs print Go-specific notices;
- no tests ran on a farm, as the hub was not paired with one;
  by the code, read and not run, the system Node would also be refused as a farm toolchain;
- no TypeScript agent skills exist;
- hub settings are typed in by hand;
  setup warned of changed config meanings on a brand-new hub and refused a `feature` label.

Red-first and drift were not exercised.
The report lists each finding with the slug it was filed under.

## Design decisions

The session that wrote the report did not clone, configure or start the trial hub,
because those commands are refused to it.
Another session ran them, and the report records that refusal as a finding of its own.

## Merge danger

**Door:** two-way
**Blast radius:** docs
