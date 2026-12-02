# Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size

`fabric-engine-redesign` · Task · sketch, fabric, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-fabric-engine-redesign.md)

## Seen (2026-12-01)

After the fabric restructure, fabric's production code grew from 40 442 to about 54 800 lines: `fabriccore` and `fabriclayout` were added beside an engine that kept its size.
`fabric-core-net-code-growth` audited every `internal/fabricengine` file against its core counterpart and found only about 1 to 1.5k behaviour-neutral deletions.
The engine's remaining 35.7k lines are git reads, snapshot readers, locks, guards, the executor and error wording, with about 8.1k comment lines.
The operator holds the growth wrong: a move into the core must shrink the engine by about what the core gains.

The restructure also cut no git operations at run time, which the operator expected it to.
Its record ruled that out: D2 caps a verb at its current git reads, and D5 and the out-of-scope list keep every verb's behaviour unchanged.
Each verb kept its own reader and runners over the old helpers, and `internal/fabricengine/executor.go`'s `runRule` loop only adds the core's decision between them.
Engine call sites of `gitexec.Run*` and `gitrepo.New` went from 330 to 363; `pull.go`'s Fetch sites from 2 to 4, with IsAncestor, `upstreamSHAAt` and CurrentSHA unchanged.
The thin engine the Sketch named was never planned as a step: D1 and D4 keep locks, guards, readers, the `Fabric` and `Topology` handles and the public verbs in the engine.

`fabric-rules-into-core` (836cd4121) moved part of the remaining rules into `internal/fabriccore`,
and its Code-Review found rules still in the engine, with top-level engine tests falling only from 472 to 465:
origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census,
the git output parsers and the seed-push outcome.
Its review also asked to restore narrow engine tests of edge cases no core row decides, under PATTERN-fabric-core's Tests rule.
Many earlier attempts to cut `internal/fabricengine`'s run time have not moved it much.

## Operator decision (2026-12-01)

Fabric is to be cut: its run time, its tests above all, must come down, and the engine's git behaviour may change to get there.

## Operator decision (2026-12-01): engine tests

`internal/fabricengine` stops testing every corner.
It keeps a few broad tests that catch most breakage, over real repositories, one per action kind and flow shape,
and drops the narrow tests of single edge cases, error wording and single states, whether or not a core row covers them.

## Idea

Redesign the engine as a thin git adapter under the core's rules, and let git behaviour change, which the restructure forbade:
- read each verb's snapshot once, from git directly (`dotgit` and in-process refs, one fetch), instead of per-verb readers over the old helpers;
- one shared runner per action kind of the core's action list replaces the per-verb runners and the helpers they wrap, so the action list is the only git sequence;
- move the rules listed above into `internal/fabriccore` as table rows;
- cut `internal/fabricengine`'s tests to the broad tests the engine-test decision names, and lower the builder call cap to match;
- rewrite PATTERN-fabric-core's Tests rule to the engine-test decision, so a review no longer asks to restore a narrow engine test.

Size the result before any run, in engine lines, git processes per verb and engine test time, so the task states reachable targets for each.
