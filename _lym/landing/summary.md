# fabricengine: cut code the fabric core already decides or duplicates

The fabric restructure moved rules into `internal/fabriccore` but left `internal/fabricengine` almost the same size.
This change deletes the engine code that the core duplicates, with behaviour unchanged:
forwarders and copied structs that only translate between engine and core, duplicated helpers,
functions no `main` reaches, and doc comments that narrate rules the core now owns.

The restructure raised fabric's production code by about 13 300 lines.
This change cuts part of that, but the goal of ending below the pre-restructure size is dropped.
Only deletions that leave behaviour unchanged are made.
A deeper engine redesign is needed for the rest and is outside this change.

## What changed

- Dead functions removed from the engine:
  `FirstParentCommits`, `CodeTreeAt`, `TrailerCommitsOf` (with its core copy and test) and `IsPushRejected`.
  `PushWeft` leaves production code and survives only as a test-only method in `export_test.go`.
- Forwarders are merged into their targets: `junctionNames` becomes `WiredNames`, and `mergeIn` folds into `MergeInAt`.
- The dead remote branch in `removeWeftWorktree` is gone, and so is the engine-side narrowing of finalize that the core already decides.
- Engine copies of core types and rules are removed in favour of the core's and layout's own:
  the clone args type gives way to `fabriclayout.CloneOptions`, which changes the signature of `CloneResetCommand` in `fabriccore`;
  `AnchorChangeFacts.rerun` is exported as `Rerun`, and the engine's `AnchorChange.rerun` and both `movesLymDir` copies are deleted;
  the engine's `joinOrNone` copy is deleted.
- `internal/fabriccore` also loses unused code in `trailer.go`.
- Tests that covered only deleted code are removed or reduced:
  `TestJunctionNames_NoFallbackOnLoadFailure`, the `PushWeftUnaffected` subtest, and a trailer test.
  The existing tests of the surviving behaviour are unchanged in what they assert.

## Size

Line counts of the Go files, at the merge base and at this branch.

| Package | Test lines | Production lines |
|---|---|---|
| `internal/fabricengine` | 48 310 → 48 330 | 35 773 → 34 996 |
| `internal/fabriccore` | 9 321 → 9 311 | 11 768 → 11 717 |
| `internal/fabriclayout` | 624 → 624 | 2 297 → 2 297 |
| `internal/fabriccli` | 7 531 → 7 531 | 4 930 → 4 930 |
| Sum | 65 786 → 65 796 | 54 768 → 53 940 |

Production code falls by 828 lines.
Test code is flat, up 10 lines: removed tests are offset by additions in `export_test.go`.
Fabric is still above its size before the restructure, which was 65 368 test and 40 442 production lines.

## Design decisions

- No behaviour is fixed or changed, so no test fails on the merge base.
  The existing tests are the guard that the cuts leave behaviour as it was.
- Only cuts that were confidently behaviour-neutral are made.
  Cuts that would need a judgement about behaviour, or an engine redesign, are left.

## To check by hand

- `Topology.Add` doc comment in `internal/fabricengine/add.go`:
  the file lost lines in this change, so confirm the comment still states the full contract:
  the `ErrBranchExists`, `*ErrAdoptLocalCheckedOut`, `*ErrRecordsWorktreeNotPair` and `*ErrNotLive`/`ErrPairNotLive` refusals,
  the records-branch refusal under an origin task branch, and the `opts.Parent` fork contract.
- The `PushWeftUnaffected` subtest was removed together with `PushWeft`, which only tests called; confirm no coverage of the surviving push path went with it.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
