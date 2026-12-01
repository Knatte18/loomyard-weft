# Collapse fabricengine scenario tests and cap their builder calls

The fabric restructure asked the engine's real-repository tests to shrink to one `tier1` test per action kind and one seam test per flow shape.
That was not built: `internal/fabricengine` kept its scenario tests, and `internal/fabriccore` gained table rows for the same rules beside them.
Fabric's `tier1` time fell 35% in the last measurement (`docs/research/speed/fabric-core-remeasure-2026-12-01.md`), short of the 50% target.

This change deletes the engine tests and subtests whose rule a `fabriccore` row now decides.
It aims to keep the tests that pin a git effect, a flow, a guard, a lock or an interleaving; not every remaining test fits that shape yet.
It also adds a test that caps the fixture builder calls in the engine's tests, so the suite does not regrow.

## What changes

- About fifty test files of `internal/fabricengine` lose scenario tests and subtests.
  The package goes from 499 to 473 top-level tests, and about 3 000 lines go, mostly subtests and per-rule setup.
- Many remaining tests are trimmed toward the git effect or flow they pin.
- `export_test.go` loses `WeftForTest` and `CommitWeftWithTrailersForTest`, which only the deleted tests used.
  `commitWeftOnlyForTest` no longer takes trailers.
- `builderbudget_test.go` is new.
  `TestEngineTests_StayWithinTheBuilderCallCap` parses the package's test files and counts calls into `internal/hubforge` and `internal/gitkit`, except `HermeticGitEnv`, which only sets the environment.
  It fails above `builderCallCap` and names the five heaviest files.
  `TestBuilderCalls` pins the counter over made-up sources.
- The cap is 2035 calls, which is the count at the branch tip.
  The same counter, `HermeticGitEnv` excluded, gives about 2 190 before this change.
- `internal/fabricengine/doc.go`, `pattern/PATTERN-fabric-core.md` and `pattern/PATTERN-single-repo-hub.md` state the new split:
  a rule is a core table row, and an engine test pins an effect, a flow, a guard, a lock or an interleaving.
  `PATTERN-single-repo-hub.md` now cites `TestPrimaryWeftBranch` in `internal/fabriccore` for the primary weft branch rule, since the engine test it named is deleted.

No production code changes.

## Design decisions

- The cap is a count over the AST, not a time budget, so it is deterministic and fails with the files to look at.
- The patterns describe the engine's tests as "a git effect, a flow, a guard, a lock or an interleaving" rather than "one test per action kind".
  Several action kinds keep more than one test where each pins a distinct effect or guard.
- A rule with no core row covering it keeps its engine test; the deletions follow core coverage, not a target count.

## To check by hand

- Whether a rule an engine test used to guard is left uncovered by every `fabriccore` row.
  The deleted tests were matched to rows by hand, so scan the deleted subtests in the diff against `internal/fabriccore`.
- The one-test-per-action-kind goal is not fully reached.
  Some action kinds keep several real-repository tests, so check that each remaining test pins something a core row cannot.
- The doc and cap header claim a test shape (a git effect, a flow, a guard, a lock or an interleaving) that not every remaining test fits.
  Check the claim in `internal/fabricengine/doc.go` and in the `builderbudget_test.go` header against the files.
- `PATTERN-single-repo-hub.md` and `PATTERN-fabric-core.md` must not name a deleted test.
  Search their test names against the tree.
- Two design questions stay open.
  Is the split of deletions between engine and core right where a core row covers only part of a deleted test?
  Does `builderCallCap` leave room for a legitimate new effect test without inviting a rule test?
- The change did not re-measure fabric's `tier1` time, so the effect on the 35% figure is unmeasured.
  Run the speed measurement from `docs/research/speed/` before claiming a further cut.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
