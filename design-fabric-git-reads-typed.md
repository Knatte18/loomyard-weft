# Engine git-output parsers move into internal/gitrepo typed reads, with one ahead-and-behind count per pair

`fabric-git-reads-typed` · Task · enhancement, fabric, git · draft

Decision record: [Sketch](decision-fabric-git-reads-typed.md)

Depends on: [`fabric-tests-flows`](design-fabric-tests-flows.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: the engine's parsers of porcelain status, `worktree list`, `ls-remote` heads and tags, `ls-tree`, `diff-tree`, numstat, `ls-files -z`, `check-ignore -z`, `branch --format` and log output, in `destroy.go`, `pushclassified.go`, `remoteleftover.go`, `worktreelist.go`, `linechange.go`, `dirtiness.go` and about 25 other engine files; the broad tests as the behaviour guard
Delivers: D4's parser step: each parse becomes an `internal/gitrepo` typed read, or goes where an in-process read replaces it, and its engine callers call that read; destroy.go's parsed reads move the same way while its destructive git calls stay; a read moved into gitrepo removes only a temporary directory it made through `internal/lymtemp`; a moved parser takes no engine test with it, and gains a gitrepo test only where no gitrepo test reaches it. D4's ahead-and-behind step: one `rev-list --left-right --count A...B` typed read, which replaces the engine's paired `IsAncestor`, `CommitsNotIn`, `HasUnpushed` and `HasUnpulled` reads of one pair; those methods stay for callers outside fabric. Each new read that runs git joins `gitrepoPinnedRunBoundMethods`. D8 and D9 bound the change: git commands may change, what each verb leaves and the exported API stay
Exports: the typed reads in internal/gitrepo, the ahead-and-behind read among them, that fabric-reader-first and fabric-runners-first call

The part changes these packages:

- internal/gitrepo (about 1100 changed lines)
- internal/fabricengine (about 550 changed lines)
- cmd/lym (about 50 changed lines)
