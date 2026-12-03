# fabric: every verb runs through the runner registry

`runRule` no longer takes a runner map.
It takes a `runEnv`, and every action kind a rule lists, but a wait, runs through the one `runnerRegistry`
in `internal/fabricengine/runners.go`; `runRule` runs a wait itself.
The per-verb steps structs, runner maps, `runnerSet`, `keepingLastError` and `keepingFirstError` are gone.
Verbs whose rules list one git effect share its runner.

The engine also runs git only through typed `internal/gitrepo` methods,
except for `destroy.go` (destructive calls and the helpers beside them) and `housekeeping.go` (`gc` and config writes).
`gitrepo.New` is called only in the snapshot reader.

The git commands the engine runs, their order and their count may differ, and so may error message wording.
What a verb leaves behind, its refusals by class, the error types and sentinels, the locks and the mutation record's entry kinds are meant to be unchanged.
No file outside `internal/fabricengine`, `internal/fabriccore`, `internal/gitrepo` and `cmd/lym` changes.

## Design decisions

**Actions carry their runners' inputs.**
`fabriccore.Action` gains the fields the moved runners need, and `fabriccore.Produced` gains the facts they return,
so rules and verb results read them from the outcomes.
Runners that act on a pair also get its handle through `runEnv`.
`ActionFastForward` merges into `ActionUpstreamFastForward`, and `ActionSetAsideTag` into a local `ActionTag`.

**Handles come from the reader.**
Reads, lock callbacks and runners that use one reader share one handle per directory.
Helpers, ownership proofs and dirtiness declarations are now passed a reader or a handle.
A reader is not safe for concurrent use, so a goroutine that reads beside its run builds its own.
Sharing is per reader, not per process: some flows, the anchor change among them, build more than one.
The exported `DropLocal` now takes the reader; it has no caller outside the engine.

**Git output parsing leaves the engine.**
The tracked-path dirtiness checks in `destroy.go` read `gitrepo`'s typed status instead of parsing porcelain text.
`internal/gitrepo` gains typed methods for clone, init, config, branch, tag, worktree, object, index and commit writes, and for patch reads.
None of them is destructive or runs `gc`.
`FetchUnderHeldRemoteRefs` is a fetch that takes no remote-refs lock.
It serves a caller that holds the lock, a fetch that writes no tracking ref,
and the records probe's fetch into a throwaway clone that only its own call writes.
The new methods that run git are added to the pinned list in `cmd/lym/gitrepoboundary_test.go`.

**`destroy.go` holds more than gated calls.**
Worktree prune, index and ref rewrites, checkouts and switches that other files ran now sit there as helpers.
Several run no gate check of their own and rely on git's refusal or on a precondition their comment states for the caller.
`ResetHard` on a `gitrepo` handle is reached only from this file.

**Guards and tests.**
The remote-refs lock guard moves from `cmd/lym` to `internal/fabricengine/remoterefslock_test.go`.
It now also flags every use of `FetchUnderHeldRemoteRefs` outside its allowlist, whose current entries each name one function.
New tests cover a parent reset refused over a tracked change on a path it rewrites,
and a records replay that keeps the commit of a run origin ended under a set-aside tag.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
