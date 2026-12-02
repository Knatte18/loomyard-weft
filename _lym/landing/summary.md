# fabric: move the engine's remaining rules into fabriccore

The last choices `internal/fabricengine` made from read state now sit in `internal/fabriccore` as rules over plain fact structs.
The engine reads the facts, calls the rule and runs the action it names.
A refusal's wording and way forward are data the core returns, and the engine adds none.
No exported verb, handle or type that code outside fabric calls changes its name or signature.

## What moves

- **Origin targets.**
  `ChooseOriginTargets` picks the branches a reconcile judges from the worktree lists, the detach markers and the run's parent.
  It asks for the run's origin record first when a run scope needs it, and `TrackedOriginTargets` keeps the targets that have a tracking ref.
  A detached worktree whose marker cannot be read is left out, as one with no marker is, so it fails no reconcile.
- **Records-commit pathspec.**
  `PlainPathspecEntries` names the entries whose match must be read, and `FilterWeftPathspec` keeps those that matched, plus every magic entry.
- **Sibling junction census.**
  `NamesWiredInSiblings` and `ScratchHeldBySibling` decide which exclude lines another worktree still holds.
  A census that could not list the worktrees, or could not read a sibling's anchor, holds every line.
- **Seed push.**
  `SeedPushMayHaveLanded` classifies a failed push from its error class.
  `JudgeUnansweredSeedPush` is a step machine over the lease answer and the listed origin tip:
  it asks for a listing, then a withdrawal, then returns a keep-the-hub or roll-back verdict with its error and way forward.
  The engine's `settleUnansweredSeedPush` loops, running the listing and the withdrawal the verdict asks for.
- **Reconcile choices.**
  `WarpBindingVerdict` now compares the two URLs itself, from the raw recorded and origin values.
  The marker settling takes a blank-marker refusal and a committed-marker read failure as separate facts, and `JudgeWarpJunctions` words the junction verdict.
- **Removal and way forward.**
  `SiblingDirtPathspec` scopes the records worktree's dirt that refuses a removal.
  `BranchStopReads` says what a stopped branch's way forward needs read, so the engine reads the directories and the blank-marker refusal only then.

## Design decisions

- The engine's git commands, their order and their count may change; what a verb leaves, its refusal classes, its error types and sentinels, and its locks stay as they were.
  An error's message wording may differ.
- Reconcile sweep facts gain `FieldSweepMigrated`, so the second read of the pair's layout after a recorded marker no longer shares a field with the first.
- `OriginTarget` is exported from the core, and the engine's local target type is gone; `DropLocal` reads the exported fields.
- The core stays free of git and I/O and imports only the standard library and `internal/fabriclayout`.

## Tests

The new rules have tier0 tests in `internal/fabriccore`, mostly as table rows; `TrackedOriginTargets` has a single case.
The health, removal and failed-push test files gain rows for `JudgeWarpJunctions`, `SiblingDirtPathspec` and `BranchStopReads`.
Only the reconcile test changes to follow the field changes above.
The engine's origin reconcile integration test follows the new target type.

## To check by hand

The description records no test result.
Run the tests of `internal/fabriccore` and `internal/fabricengine`, and those of the packages outside fabric that import the engine.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
