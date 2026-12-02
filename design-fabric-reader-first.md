# One snapshot reader keyed on fabriccore's fields, used by add, clone, checkout, detach, cleanup, prune, remove, takeover and reconcile

`fabric-reader-first` · Task · enhancement, fabric, git · starting · Worktree-Create

Decision record: [Sketch](decision-fabric-reader-first.md)

Depends on: [`fabric-core-last-rules`](design-fabric-core-last-rules.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: `runRule`'s `snapshotRead` parameter in executor.go and the per-verb read methods of the steps and run structs; fabric-git-reads-typed's typed reads; fabric-core-last-rules' fact fields
Delivers: D2's reader: one read function per fabriccore snapshot field, each field read once a phase and again only when an answer's `Reread` names it, read again under a later phase's lock; ref, `HEAD`, upstream, branch and worktree list reads in-process through `internal/dotgit` and gitrepo's go-git reads, falling back to git when `extensions.refStorage` is not `files`; a new gitrepo typed read of the repository-local `remote.*` and `branch.*` keys through go-git's `Repository.Config`, and one of `git rev-parse --git-path hooks`; `gitrepo.New` called in the reader for the verbs it serves, the reader holding the handles their lock callbacks use. The verbs add, clone, checkout, detach, cleanup and its remote warp, prune, remove and remote teardown, takeover, task-branch discard, reconcile and origin reconcile pass the reader to `runRule` and lose their own read closures; D8 and D9 bound the change
Exports: the reader type, its field registry and its handle accessors in internal/fabricengine, which fabric-reader-rest extends and the runner registry takes

The part changes these packages:

- internal/fabricengine (about 1150 changed lines)
- internal/gitrepo (about 200 changed lines)
- cmd/lym (about 20 changed lines)
