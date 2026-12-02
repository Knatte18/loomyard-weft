# fabricengine: one snapshot reader keyed on fabriccore's fields

Each of the verbs add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile used to keep its own read closures over the old helpers.
Those verbs now read their snapshot through one shared `snapshotReader` in `internal/fabricengine/snapshotread.go`, keyed on the `fabriccore.Field` constants, and pass it to `runRule`.
Their per-verb read closures are replaced by the reader's field reads.
Pull keeps its own read function, which `runRule` takes as a `snapshotRead` adapter.

## What changes

- The reader holds one read function per field.
  A field is read once a phase, and again in that phase only when an answer's reread names it.
  A field asked in a later phase is read again under that phase's lock, which keeps the lock's protection against another process's change between phases.
- A cursor field, whose every ask reads the item a walk or a retry loop stands on, is read on each ask.
- Ref, `HEAD`, upstream, branch and worktree list reads run in process through `internal/dotgit` and `internal/gitrepo`'s go-git reads.
  A repository whose `extensions.refStorage` is not `files` is read through git instead.
- A field whose read fetches fetches its side at most once a phase, and again only when an answer's reread names it.
- The reader opens one repository handle per directory, which its reads and the verbs' lock callbacks share.
- The verbs' remote warp, remote teardown, task-branch discard, takeover write and origin reconcile read through the same reader.
- `internal/gitrepo` gains two reads:
  - `Repo.LocalConfig` reads a `remote.<name>.<key>` or `branch.<name>.<key>` key from the repository's own config file in process, through go-git's `Repository.Config`.
    Any other key is an error.
    Global and system config are not read, since `Repository.ConfigScoped` would merge them in.
    A repository go-git cannot open is read through `git config`, which does cover those layers.
  - `Repo.HeadBranchThroughGit` reads the branch `HEAD` names through git, for a repository whose ref storage is not `files`.
- No hooks-path read is added: the existing git read of the hooks path stays, since `core.hooksPath` may come from global or system config.

## Design decisions

- The engine's git commands, their order and their count change.
  What a successful verb leaves does not: its refs, worktrees, tags, junctions and files, the refusals it makes and when, the error types and sentinels callers test with `errors.Is` or `errors.As`, the locks it takes (the remote-refs lock included), and the mutation record's entries.
  The archive tag before a records branch's teardown, the push order and the housekeeping are kept.
  An error's message wording may change.
- The exported names and signatures of the engine's verbs, handles and types stay source-compatible, so packages outside fabric build unchanged.
  `cmd/lym/gitrepoboundary_test.go` only gains `HeadBranchThroughGit` in `gitrepoPinnedRunBoundMethods`.
- A verb that keeps a read function of its own, as pull does, passes it as a `snapshotRead`, which reads on every ask.
- A detached child reads its own snapshot under its own lock.
- `snapshotread_reftable_test.go` covers the non-`files` fallback, and the broad flow, lock and merge tests cover the reader's phases.

## To check by hand

- The reader's phase logic in `snapshotread.go` and the lock interleaving: a field asked before and under a verb's lock refuses or acts on the value another process wrote between the two.
- Some of the verbs moved onto the reader in this change still hold a repository handle outside it, in private fields of their own steps or run structs.
  Check that each such handle is one the lock callbacks need, or route it through the reader's handle accessors.

## Merge danger

The additions to `internal/gitrepo` (`LocalConfig`, `HeadBranchThroughGit`) are additive and only the reader calls them, so the radius is the engine.

**Door:** two-way
**Blast radius:** fabricengine
