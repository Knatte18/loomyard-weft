# Redesign fabricengine into a thin git adapter so fabric shrinks below its pre-restructure size

`fabric-engine-redesign` · Task · enhancement, fabric · draft

Depends on: [`fabric-engine-tests-collapse`](design-fabric-engine-tests-collapse.md)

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

## Operator decision (2026-12-01)

Fabric is to be cut: its run time, its tests above all, must come down, and the engine's git behaviour may change to get there.

## Idea

Redesign the engine as a thin git adapter under the core's rules, and let git behaviour change, which the restructure forbade:
- read each verb's snapshot once, from git directly (`dotgit` and in-process refs, one fetch), instead of per-verb readers over the old helpers;
- one shared runner per action kind of the core's action list replaces the per-verb runners and the helpers they wrap, so the action list is the only git sequence.

Size the result before any run, in engine lines and git processes per verb, so the task states reachable targets for both.
