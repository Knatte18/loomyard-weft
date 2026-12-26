# Study energy-state-analyzer for ideas lym or scribe can use

Adds the report `docs/research/energy-analyzer-study.md` and lists it in the research index, with status `open`.
No code changes.

The report reads the open source code quality tool energy-state-analyzer at commit `6875797f` and compares it with what lym and scribe do today.
It finds six ideas worth taking over, the best first:

1. Lines in scribe's code skill and the C# `numerics` lens on parameters a caller can swap and on boolean flags.
2. Lines in scribe's code skill on treating a finding: keep the better code, and never loosen a rule to pass.
3. .NET's own complexity rule, CA1502, as a build error in a C# repository.
4. A report of functions a change makes too long, measured against the merge base; the report advises to wait with it.
5. Picking files to refactor by how often they change.
6. One trial by hand of the tool's search for duplicates on a C# repository.

It advises against using the tool itself in gates:
it reads no Go, and its own recorded C# results report a flat `else if` chain as deep nesting.

## Design decisions

- Nothing from the studied repository was built, installed or run.
  Its C# behaviour is read from its source and from the results it records for its own tests.
- The counts of long functions and of commits per file come from `git` and `awk` over this repository;
  the report states how each was counted.

## Not run

- The trial of the duplicate search and the CA1502 rule on a real C# repository.
  The report names both as not tried.

## Merge danger

**Door:** two-way
**Blast radius:** docs
