# Fold preflight's per-row hub builds into one ordered flow

`internal/preflight`'s integration tests built a fresh hub for every test and table row, 22 hub builds in all.
They now build two.
Every rule the old tests checked is still a step or a row.
No production code changes.

## What changes

- `TestHub` builds one hub anchored at the repository root and runs ordered steps on it:
  - the healthy checks: the pair reports OK, both predicates hold at the worktree, only `HubPresent` holds at the board, and `ResolveMode` picks hub mode.
  - every `CheckResolved` failure row (PrimeName failure, the dirty-repo shapes, fabric not ready, branch mismatch, config load failure, dirty plus diverged, and the six broken-junction shapes).
    Each row corrupts the hub, asserts its exact CheckID set and then undoes the corruption.
  - the missing-optional-junction repair by `Reconcile`, the refusal of a wired worktree's subdirectory, the hub missing its board `_lym`, lym's own state being exempt from worktree-clean, and, last, the subpath-anchored hub.
- `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor` keeps the one hub that has to stay separate.
  A subdirectory anchor moves `_lym` below the worktree root, so it can't share the root-anchored hub.
- `TestOutsideAHub` holds the no-hub cases of `Check` and `ResolveMode`: outside any repository, and at the root or in a subdirectory of a plain repository.
- The old tests deleted `.git`, the paired records worktree and the board's `_lym`.
  The flow renames each aside and moves it back after its check, so the hub stays usable.

## Figures

These are counts for the package's slower integration test suite, on the same farm machine before and after:

| | processes | git calls | top-level tests |
|---|---|---|---|
| before | 320 | 320 | 7 |
| after | 208 | 208 | 4 |

The first after measurement stopped on a fixture path clash: the refuse step's probe directory already existed in the hub fixture.
This change fixes that clash, and the figures above come from the repeated measurement, where every test passed.

## Design decisions

- A failed step ends the flow, since later steps assume the hub was restored.
- Steps that leave state behind (the own-state files, the anchor marker) run after every step that needs a clean pair.
  The step that re-anchors at `sub` runs last.

## Merge danger

**Door:** two-way
**Blast radius:** tests
