# Share gate tier passes across a hub's worktrees by tree hash

`lym gate test` already carries a passed tier forward over an unchanged tree, but only from the record of the worktree it runs in.
A gate whose tree another worktree already passed therefore ran again in full.
Issue #401 is the plain case: a beam's landing ran the parent's `finalize` gate on a merged tree that its last member's landing gate had just passed in the member's worktree.

## What changes

- Every tier pass a call in a hub records now also goes to a hub-wide record, `green-hub.json` in the hub's gate directory, the one that holds the slot pool.
- Every call in a hub reads that record's entries for HEAD's tree beside its own worktree's `green.json`.
  A tier the hub record holds green for the tree carries as it would on the worktree record: it takes no slot, runs nothing and names the earlier run it reuses.
- The key is unchanged: the tree hash, the tier's fingerprint (its whole declaration, so a changed tier never carries), the module directory, the args and the held-back tests.
  Any tree difference, such as a parent commit the beam lacks, finds no entry and runs the tier.
- The hub record holds only passes that ran on their tree, never an inert-history carry.
  So a `finalize` call, which stands only on a pass of its own exact tree, can use every entry it finds there.
- A hub write joins entries as a worktree write does and keeps the entries of the 50 trees written last.
- `hubgeom.GateDir` names the hub's gate directory, and `GateSlots` now takes its pool directory from it.

## Where a gate runs, and whether its tree can equal one already gated

- **Writer's own gate** (`darn-write`), in the task worktree.
  An arrival on an unchanged tree skips on the worktree's verify record.
  A tier an earlier call passed on the tree carries on the worktree's green record.
  No other worktree gates that tree first.
- **Code-Review's fixer gate** (`code-burler-fix`), in the task worktree.
  When the fixer made no commit, the tree is the one the writer's gate passed.
  Its tiers carry on the worktree record, which is keyed by tier and not by gate key.
- **Arras batch gates and plan-level verify** (`card`, `batch` and the verify key), in the task worktree.
  These gates are covered by the worktree record, as above.
- **Parent-Align** (`landing`), in the task worktree after merging the parent's tip.
  A merge that brought nothing leaves a tree that was already gated there, and the worktree record covers it.
- **Finalize**, in the task worktree: the lock-free pre-verify and the gate under the lock.
  A gate under the lock on the tree the pre-verify passed was already skipped.
- **Landing batch chain gate**, in the leader's worktree detached at the chain's tip.
  A chain whose tree equals a member's pre-verified tree, such as one member on an unmoved parent, was gated in another worktree.
  This change covers that case.
- **Beam landing**, in the beam's worktree.
  When the parent holds no commit the beam lacks, the tree is the one the last member's landing gate passed in the member's worktree.
  This change covers that case.

## Design decisions

- The pass record stays per tier inside `lym gate test` rather than a new record per gate key and tier list at each verify site.
  The tier fingerprint already catches any change to a tier, not only a change in the list of tiers.
  Every site, and a manual run, gets the reuse through the one call every site makes.
- Each worktree keeps its own record unchanged.
  Moving every worktree onto one shared file would let one worktree's writes prune another worktree's current entries.
- A member's landing gate may have narrowed tier0 to its change (`--tier0-base` or `--diff`).
  Such a pass is recorded per package, so under the Go scoper a beam's tier0 then runs only the packages that pass left out.
  The tiers the member ran whole carry entirely.
  A narrowed pass never stands in for a whole one.
- The run logs an entry names may sit in another worktree, and that worktree can be gone by the time a later call reuses the pass.
  The reuse line then names a log that no longer exists.

## Tests

- `TestGreenRecord` adds a row for the hub write's pruning: the trees written last are kept, older trees dropped, and each kept tree keeps all its entries.
- `TestGreenRunRecordPass` now checks that every recorded pass also reaches the hub record.
  It also records a pass in one repository and opens a second repository with the same content against the same hub record.
  That second call's exact-tree lookup finds the pass.

## Merge danger

**Door:** two-way
**Blast radius:** gate
