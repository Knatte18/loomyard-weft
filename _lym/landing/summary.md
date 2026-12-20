# PrimeOfHub no longer takes a foreign clone for the hub's prime

`hubgeom.PrimeOfHub` read the hub directory in name order and took the answer of the first child that resolved as a worktree.
A standalone clone that sorted before the prime was its own main worktree, so it was taken for the prime,
and `lym machine start` failed on the clone's missing records sibling.

## What changes

- Only a worktree with its records sibling beside it is asked which worktree is the prime,
  so a checkout without one, such as a standalone clone, is skipped.
- An answer counts only when the main worktree it names is a child of the hub directory.
- When the counted answers name different primes, the call fails and lists each prime with the worktrees that name it.
- A prime with no records sibling of its own is still found when another worktree that has one names it.
  When none does, the hub now resolves to no prime, where it resolved before.
- The no-prime, two-prime and unreadable-hub errors each carry their own way forward.
  `viewcli` no longer appends a way forward of its own:
  the handed-hub path returns the error unchanged, and the hubs panel adds only `, then reload the page`.
- `lym machine setup`'s warning for a hub whose config does not load drops its own `way forward:` label,
  which doubled the label of an underlying error that carries one.
  An underlying error without one now leaves the warning with no `way forward:`.

## Design decisions

The records sibling is the only test of whether a worktree belongs to the hub; the hub registry is not consulted.
Matching the registry's repository would admit a frozen clone of that same repository, which has to be skipped.
A foreign checkout that does have a records sibling still counts,
and as its own main worktree inside the hub it produces the two-prime error.

## To check

- A prime whose records sibling is missing, with no other paired worktree naming it, gets the no-prime error
  (`PrimeOfHub` in `internal/hubgeom/primeofhub.go`).
  Check that this is acceptable without a route through the hub registry.
- The new no-prime text broke the old assertion of `TestListHubs` in `internal/viewcli/hubs_test.go`,
  and the expected text there is rewritten with it.
  Check that the wording reads well on the hubs panel.
- No test covers a paired worktree whose main worktree lies outside the hub directory
  (`mainWorktreeInHub` in `internal/hubgeom/primeofhub.go`).

## Merge danger

**Door:** two-way
**Blast radius:** hubgeom
