# Move fabricengine rules into fabriccore rows and cut their engine tests

The previous cut of the fabric engine's tests deleted only tests whose rule a `fabriccore` row already decided.
Most of the remaining tests asserted rules that lived only in `internal/fabricengine`, so deleting them would have lost coverage.
This change moves eleven groups of those rules into `internal/fabriccore` as pure functions with `tier0` table tests,
makes the engine call them, and deletes or trims the engine tests the new rows decide.

## What changes

- `internal/fabriccore` gains these rules, each in its own new file with a table test beside it:
  - `rewrite.go`: whether origin rewound a branch, rewrote its history or left a local commit unpushed, judged from the tracking reflog's values (`ClassifyRewrite`, `FirstUnreached`, `TrackingValues`).
  - `treeanchor.go`: which anchor a committed tree carries, whether a marker is blank, and how a path moves between anchors.
  - `codetipread.go`, `detachrestore.go`: when a kept reading of origin's code tip still answers, whether a transition's tip is missing, and what restoring a detached code worktree does.
  - `pushowed.go`, `reconcileff.go`, `recordslive.go`: whether a failed push is owed, which dirty paths block a reconcile's fast-forward and when it waits on the push lock again, and a records branch's liveness without origin.
  - `resetremote.go`, `droplocal.go`: what a code reset does to a pair's remote task branch, and which pairs a local drop acts on.
  - `worktreelist.go`: the live worktree on a branch, registered linked worktrees, task path kinds, present record paths and a pair's newest commit time.
  - `commitguard.go`, `boltstage.go`, `cleanreason.go`: which merge state refuses a commit, which written board paths are staged and recorded, and the reason a pair is not clean.
  - `health.go`: a pair's health verdict, its junctions' verdict, the status sync line and the failed-scan pollution entry.
  - `warpbinding.go`, `clonechecks.go`: code store URL comparison, binding resolution, a hub's repository URL, a clone's directory and empty-checkout refusals, and the hub name a URL gives.
  - `landingreads.go`: which commit lands each run, whether a branch is ahead by owed tips alone, range landings by run, and how a code move onto a landing tip ends.
  - `beamline.go`: a beam line's parent refusal, records-only commits and the commits a merged pull request lacks.
- Where the set of git questions depends on earlier answers, the core rule takes a function that answers them, as `fabriccore.ReachableAnchor` already does.
  The engine reads only what the rule asks for, so its git calls keep their order.
- The engine keeps every read, lock, guard and destructive primitive.
  Engine functions that were the rule now read the facts, call the core and map its answer to the engine's existing errors.
  `trailerValue` is gone in favour of `fabriccore.TrailerValue`, and `PrimeCodeRefusalStands` calls `fabriccore.RefusedPushStands`.
- `internal/fabricengine`'s tests lose 1239 lines and gain 197.
  Top-level engine tests go from 473 to 463, and many more lose subtests and rows.
  `export_test.go` drops `MatchParentBranchForTest` and `TreeAnchorForTest`.
- `builderCallCap` in `internal/fabricengine/builderbudget_test.go` falls from 2035 to 1984, the count of fixture builder calls the engine's tests now make.
- The `fabriccore` package doc names each moved rule.

## Design decisions

- An engine test stays where it also pins a git effect, a flow, a guard, a lock or an interleaving, trimmed to that effect.
  Examples: the reflog surviving a fetch, the kept code-tip answer with its commit object deleted, a real untracked file making a pair not clean, and junction shapes read from disk.
- Tests that pin which real refs feed a rule stay, although the rule itself is a core row.
  These include `TestRunCommitsAhead`, `TestTipsOnOrigin`, `TestMergeStateActive` and `TestFabric_MergeInOnly`.
  They test the engine's reads (pruned tracking refs, held refs, merge-state probes), which no core row reaches.
- A few pure engine helpers stay in the engine as one-line delegates because files outside a move still call them: `anchorJoin`, `normalizeWarpURL`, `warpURLTransportIdentity`, `listsLinkedWorktree`.
- Rules that classify engine or git error types (`outcomeClassOf`, the seed-push causes) stay in the engine, since the core cannot import those types.

## Behaviour changes

- `treeAnchor` still lists a tree's directories only when no marker decides.
- A board write now judges every written path before it records any `file_written` entry.
  On a failed path read, the mutation record holds no partial `file_written` entries.
- `checkJunctionHealth` keeps its verdict text, but its read errors now name the read that failed.
  Before, they read `lstat error: ...` or `resolve warp link: ...`.
- `PrimeCodeRefusalStands` now reads the code branch whenever a code-side failed-push record exists, not only a refused one.
  The difference shows only when that branch read fails while only owed records exist.

## To check by hand

- The aim of about one real-repository test per action kind and one per flow shape is not reached.
  The engine keeps 463 top-level tests.
  The remaining weight sits in the clone, one-repository, push and anchor-change tests, which pin git effects and flows.
  Rules still in the engine: origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census, git output parsers, and the seed-push outcome.
- Compare each deleted engine assertion against the core row named in its commit message.
  The moves were matched by hand.
- The change did not re-measure fabric's `tier1` time.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
