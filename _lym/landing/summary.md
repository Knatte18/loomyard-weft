# fabricengine: drop tests fabriccore covers, cap fixture builder calls

The engine's tests still re-proved, over real repositories, decisions that `internal/fabriccore` now asserts as table rows over made-up snapshots.
This change deletes those tests and rows, and adds a test that caps the fixture builder calls in `internal/fabricengine`'s test files, so new rule tests go to the core instead.

## What changes

- **Deleted engine tests.** Each deleted test, subtest or table row asserted a refusal, a verdict or an action list that a named `fabriccore` row already asserts.
  Examples: the add, checkout and clone refusals, the push-side retry and owed classes, the cleanup and teardown failure paths, the hub-pull stop verdicts and the run-ahead reads.
  Helpers, fixtures and `export_test.go` accessors left without a caller went with them.
  A table or subtest group left with one case was flattened into a plain test body.
- **Builder-call cap.** `TestEngineTests_StayWithinTheBuilderCallCap` (`internal/fabricengine/builderbudget_test.go`, `tier0`) parses every test file of the package.
  It counts calls to `internal/hubforge` and `internal/gitkit` functions, leaving out `HermeticGitEnv`, and fails above `builderCallCap`.
  The failure names the heaviest files and the way forward: a table row in `internal/fabriccore`, or an extension of the engine's existing test of the action kind or flow shape.
  `TestBuilderCalls` pins the counter over import aliases, non-call references and the excluded function.
- **Docs.** `internal/fabricengine/doc.go`'s test layout and `pattern/PATTERN-fabric-core.md`'s Tests section state the deletion rule and the cap.

## Figures

Counted from the tree before and after this change:

| | Before | After |
|---|---|---|
| Top-level `Test` functions in `internal/fabricengine` | 499 | 470, two of them the new cap tests |
| `hubforge` and `gitkit` calls in its test files, `HermeticGitEnv` left out | 2,195 | 2,026 |
| Lines of its test files | | 3,184 deleted, 353 added |

No test time was measured, so this description makes no claim about `tier1` time.

## Design decisions

- **What was kept.** A test stays when no core row asserts what it pins. That covers:
  - a git effect of an action kind;
  - an end-to-end flow;
  - a guard of `destroy.go`, a lock or an interleaving;
  - a read no core rule decides, such as porcelain parsing, reflog facts or the snapshot reader;
  - a rule decision that has no core row.

  Most of the package falls in these classes, so the cut is far smaller than one test per action kind and flow shape would give.
  Cutting further needs the rules without a core row to move into `internal/fabriccore` first.
- **Close calls kept.** Some tests assert a decision a core row covers, but they are also the only test of the engine's real git read behind that decision. These stay:
  - the reconcile rows for a dirty weft fast-forward and for an anchor stop read at origin's tip;
  - the push row for an uncommitted change on a replayed path;
  - the cleanup test for a detached warp head;
  - the reconcile test for a pair that vanished mid-walk;
  - the test that a divergent warp binding record is left unwritten;
  - the merge-continue test for staged content with no live merge.
- **`structuraldirs_test.go` kept in part.** Only its assertion that `.lym` is a reserved hub name remains, since no other test asserts it.
- **Cap value.** `builderCallCap` is the count of this tree, 2,026, so the cap holds today's suite and stops it from growing.
  Lowering it after a later cut is an edit of the one constant.

## Merge danger

**Door:** two-way
**Blast radius:** `fabricengine`
