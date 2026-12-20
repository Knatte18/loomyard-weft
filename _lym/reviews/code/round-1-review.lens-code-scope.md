```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the Goal points of the decision record.

**Decisions** (the record has no `Added after Discussion` entries):
- W1: the first Wanted bullet. `PrimeOfHub` takes only a child of the hub's own repository as the hub registry records it, or one with a weft sibling, and skips any other git checkout.
- W2: the second Wanted bullet. When two children both claim to be the prime, the error names both instead of picking one by name order.

**Per change:**
- C1, the records-sibling check before `PrimeName` (`internal/hubgeom/primeofhub.go:36-38`): traces to W1, but builds only its weft-sibling route.
- C2, collecting every claimant, deduplicating by name and refusing more than one with an error naming each (`primeofhub.go:27,43-56`): traces to W2.
- C3, the zero-claimant error text that now says "with a records sibling" (`primeofhub.go:49`): forced by C1.
- C4, the doc comment of `PrimeOfHub` (`primeofhub.go:17-21`): forced by C1 and C2.
- C5, the package doc lines (`internal/hubgeom/doc.go:34-35`): forced by C1.
- C6, the new test step and the file header in `internal/hubgeom/geometry_integration_test.go`: forced by C1 and C2, as their test.

**Per decision:**
- W1: built by C1, partly. The hub-registry route is not built; see F1.
- W2: built by C2. Its claimants are the main-worktree names they resolve to, not the children; see F2.

No change traces to no decision, so there is no unrequested scope.

**Findings:**

F1. Severity MEDIUM, class `scope`, location `internal/hubgeom/primeofhub.go:36-38`.
Summary: W1's first route is not built, so a child of the hub's own repository with no records sibling is now refused when the bullet admits it.
- The bullet admits a child "of the hub's own repository, as the hub registry records it, or one that has a weft sibling" (`_lym/discussion/decision-record.md:16`).
- The code admits a child only when `fabricengine.RecordsWorktree(location)` is a directory.
- The hub's prime with its records sibling missing resolved before the change. `madeWorktreeAnchorRel` gives the prime "." with no sibling check (`internal/lymcwd/lymcwd.go:283-285`), so `ResolveWorktree` and `PrimeName` succeed on it.
- Now every hub-wide caller gets the zero-claimant error (`primeofhub.go:49`), which names no way forward. Those callers are `lym machine start`'s hubStart, setup, forget, peer link, hubfacts and view.
- `_lym/landing/summary.md` argues the registry would not skip the Seen case. But in the bullet the registry is a route that admits a child, not one that skips it, so that argument does not license leaving it out.
- Fix: admit a child whose repository matches the `Repository` of the hub's registry entry (`internal/hubregistry/hubregistry.go:79-80`) even without a records sibling. Otherwise defer the narrowing to the parent as a ruling.

F2. Severity LOW, class `scope`, location `internal/hubgeom/primeofhub.go:39-45,53-55`.
Summary: W2 asks the error to name the two children that claim, but it names the base names of the main worktrees they resolve to.
- For a main worktree in the hub the two names are the same.
- A child that is a linked worktree of an outside repository and has a records sibling is named by the outside main worktree's base name. That directory is not in the hub, so the error's way forward ("move each checkout that is not the hub's own out of" the hub) points at nothing the operator can find there.
- Two claimants that resolve to the same base name collapse into one entry and raise no error.
- Evidence: `PrimeName` returns `filepath.Base` of the main entry's path (`internal/fabricengine/worktreelist.go:111-123`), and `slices.Contains` deduplicates on that name (`primeofhub.go:43`).
- Fix: record and report each claiming child's own name, its `location.WorktreeName`, beside the prime it names.

Tool calls: none. Everything I needed was already in my context. I created no throwaway repositories.
