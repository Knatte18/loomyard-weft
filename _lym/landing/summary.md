# Remove dead key-name functions; allowlist the table renderer's helpers

Removing `stopclass.RenderActionsAt` and the orch's autonomy role files left six production functions that no main package reaches,
and `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym` failed on each.
This change removes three of them and admits the other three to the guard's allowlist.

## Removed

`loomengine.DiscussionInteractiveKeyName`, `loomengine.RaddleAutoApproveKeyName` and `driftengine.JudgeAskParentKeyName`
had one caller left, the overview autonomy table's test in `internal/orchengine`.
They are deleted, along with the line in `driftengine`'s package doc that described `JudgeAskParentKeyName`.
The test now builds each name the way it already built the `beam` keys:

- the loom and motif keys through `loomengine.FullKeyName`, from the paths `DiscussionInteractiveKey` and `RaddleAutoApproveKey`;
- the drift key through `configengine.KeyName`, from `driftengine.ConfigModule` and `driftengine.KeyJudgeAskParent`, which were already exported.

## Admitted

The `rowNames` methods `name`, `text` and `cell` fill a row's text and cells for `stopclass.RenderActions`, their only caller.
`RenderActions` already has an allowlist entry, because it renders the package's unexported settlement table for the overview test.
The three methods get entries next to it, since nothing reaches them except through `RenderActions`.

## Design decisions

- The fix for each function is either "remove it" or "wire a main back to it".
  Neither fits the `rowNames` methods.
  Nothing but tests needs them, but they belong to an allowlisted renderer that cannot move into a test file:
  it reads `stopclass`'s unexported table, and tests of another package call it.
  So the methods go on the allowlist instead.
- The two loom key paths are now exported constants: `discussionInteractiveKey` became `DiscussionInteractiveKey`, and `raddleAutoApproveKey` became `RaddleAutoApproveKey`.
  The test therefore names both keys from named constants instead of literal strings.
  This follows the existing exported `PlanAhead*Key` paths in the same file.

## Merge danger

**Door:** two-way
**Blast radius:** tests
