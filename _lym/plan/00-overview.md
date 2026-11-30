---
format: 5
approved: true
language: go
---

# Plan: Fabric core: add, clone, adopt, junctions, weft wiring and the hub workspace move to the core; the vscode import is cut

Part 6 of the fabric git-free core chain.
It moves the rules of add and its adopt, anchor, parent and fork steps, clone and its reset check, checkout and the checkout state, the exclude lines and name sets, the junctions, the scratch link and unwire, the pair-branch reads and the hub workspace layout into `internal/fabriccore`.
Add, checkout and clone run as core flows whose rollback is the inverse action list; add takes the run-records root through the required seam, cutting `internal/shedrun` out of `add.go`, `addanchor.go` and `forkrecords.go`.
The workspace builder seam cuts `internal/vscode` out of `internal/fabricengine`, with the IDE module's builder in `internal/ideengine`, installed by `cmd/lym`.
Each card shrinks the fabric tests it touches, and card 3 ends this concern's test imports above fabric.

## Card Index

1 — hub-workspace-layout — move the hub workspace layout and stale beam file rules into fabriccore
2 — workspace-builder-seam — build the hub workspace file through the IDE module's builder seam and cut internal/vscode out of fabricengine
3 — fabric-test-imports — drop the clone, worktree seam and run-records tests' imports above fabric
4 — exclude-and-name-rules — move the exclude-line and name-set rules into fabriccore
5 — junction-and-scratch-rules — move the junction, scratch link and unwire rules into fabriccore
6 — pair-branch-rules — read a pair's task branch as a core flow
7 — add-preflight-rules — move the add pre-flight rules for a parent, a held branch and an anchor into fabriccore
8 — add-flow — run add as a core flow with its rollback as the inverse action list
9 — checkout-flow — run checkout as a core flow with its rollback as the inverse action list
10 — clone-rules — move the clone's refusals, ways forward and hub-work rules into fabriccore
11 — clone-flow — run the clone as a core flow with its teardown as the inverse action
12 — binary-seams-test — run fabric verbs through the lym binary to show its seams are installed

## Shared Decisions

- **Two shapes of core rule.**
  A verb with effects, add (card 8), checkout (card 9) and clone (card 11), runs as a core flow through `runRule`, as part 5's verbs do (D2, D3, D6):
  each read today's code makes between two decisions is a field of a phase the rule asks for, so no verb starts more git processes than today;
  each effect is an action kind whose runner is today's code for it, through `destroy.go` where today's is (D4), recording today's entries;
  an action whose result the rule branches on ends its list (D3).
  A read-only verb with an order of reads, the pair-branch read (card 6), runs as a flow with no action.
  Rules that sit inside an engine primitive, the layout, exclude, name-set, junction, scratch, pre-flight and clone rules of cards 1, 4, 5, 7 and 10, are pure functions the engine calls with what it read; the primitive keeps its reads, locks and effects.
- **Rollback is the inverse action list.**
  Add's and checkout's rollback and the clone's teardown are core functions over the executed actions and the snapshot's pre-creation facts (D4).
  The inverse of every action that ran is listed, the failed one included, since it may have left part of its effect, as checkout's switch back is;
  the one exception is a failed action whose runner recorded that it made nothing, such as add's code worktree add (card 8), which gets no inverse.
  Each flow's steps keep the error of the first action that failed, which no inverse action or regeneration overwrites, and the verb returns that error as today.
  A failed inverse action ends its list and the rule answers the rest, so a failure stops no other inverse step, as today.
  The engine keeps each creation's ownership token, `createdToken` or `createdBranchToken`, in the runner of the creating action, for the inverse to present to `destroy.go`.
- **Locks stay where they are.**
  Add's teardown lock is taken before its flow; `opts.Hold` is the lock of the flow's under-lock phase, and add's regeneration is the flow's last action so it still runs under the hold; the hub workspace lock, the exclude lock, the move lock and the weft write lock stay inside the primitives that take them today (D4).
- **Stops that name no way forward.**
  A `*fabriccore.Refusal` names its way forward (`internal/fabriccore/answer.go`), and D5 keeps every message as today.
  So a stop whose today's text names no way forward, such as a junction's unresolvable target, add's "no remote configured" or clone's "weft URL is required", is returned by the rule as a stop in the facts or as text a verdict hands back, and the engine returns today's error; only a stop whose text names its way forward is a `*Refusal`.
- **Files with no decision to move.**
  `CommitShortname` (`shortnamecommit.go`), `createWeftWorktree` and `removeWeftWorktree` (`weftwiring.go`), `reusableRecordsWorktree` (`addadoptonly.go`, whose match needs `samePath`'s disk read) and `PairParts` (`pairparts.go`, over the removal's facts part 3 moved) hold reads and effects and no rule of their own, so they stay engine code; `removeJunctionRecords`' continue-past-failure loop is an effect loop that `TestRemoveJunctionRecords_ContinuesPastFailure` pins.
- **The workspace builder seam.**
  It is the one optional seam this part adds (D13).
  Fabric describes each file in its own vocabulary, `fabriclayout.WorkspaceFile`, and writes the bytes the builder returns through the hub `os.Root`; with no builder a regeneration writes and removes no workspace file.
  Fabric's tests install no builder and read what fabric would hand one through `HubWorkspaceFilesForTest`;
  every assertion on a written, removed or recorded workspace file, and on a failing builder, lives in `internal/ideengine`'s tests over the real builder (the parent's added entry "Workspace file assertions live in ideengine tests").
  The IDE module's real builder is tested in `internal/ideengine` (D13).
- **Required seams.**
  Add now takes the run-records root through `RunRecordPaths.RunsRootRel` and refuses a process that has not supplied it, through `fabriccore.RefuseUnsupplied`, as the earlier parts' verbs do (D13); `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` gains its row.
- **Every engine branch a core rule feeds keeps a test.**
  A tier1 test is deleted only when a core row holds its rule and no other assertion of it pins an engine read, an error mapping, a mutation entry or an effect.
  Each moved verb with effects keeps one test that asserts its printed mutation entries as a literal list, written against today's code (D4, D5).
- **Change descriptions.**
  Each card's commit lists the tests it deleted with what now holds each, and, for each test it kept or moved, the rule that test alone guards, as the parent's added entry "The restructure cuts fabric's test code" asks.
- **Tier0 budget.**
  The new tier0 tests of cards 1, 2 and 4 to 11 add about 0.7 seconds to one tier0 run, within the 60 seconds.
