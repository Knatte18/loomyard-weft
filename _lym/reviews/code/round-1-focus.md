---
round: 1
focus:
  - "Done-when and listing: the record asks for the fabric engine's tier1 git calls to fall by half from 8,418 and for the git processes of `fabricengine` and `fabriccli` to be listed by subcommand. Settle what the commits and the change description show about the measured count and that listing, and how much of any fall comes from the test rig against production code."
  - "Change bullets: check every read subcommand `fabricengine` and `fabriccli` still start through `internal/gitrepo` (rev-parse, cat-file, ls-tree, show, log, for-each-ref, merge-base and the like) against the reads moved, and whether any write sequence git can batch into one process was batched."
  - "Parity of the ancestry walk (`inprocess.go`, `ancestry.go`, `push.go`): compare `reaches`, `commitOf` and `headOutsideUpstreamInProcess` with `git merge-base --is-ancestor` and `rev-list --count` for replace refs and grafts, shallow or missing history, tags, the walk limit, and unresolved or gone upstreams."
  - "Parity of the ref, worktree and reflog reads (`refscan_inprocess.go`): settle whether empty results, pattern matching, broken or dangling refs, unborn or detached HEAD, packed against loose refs, linked and bare checkouts, and reflog lines git treats differently give the same answer and error type as git."
  - "Parity of the index reads (`merge.go`, `treereads.go`): settle whether `Files` and `ConflictedFiles` match git for split or sparse indexes, unknown extensions, submodules, case-folding or unicode-normalising config, and pathspec forms `isPlainPathspec` accepts."
  - "Conditions for reading in process: `readsInProcess` checks the wrapper and `extensions.refstorage`. Settle what else makes go-git answer unlike git (environment variables, object alternates, other extensions or object formats), and whether the shared object store can give stale answers right after a git process writes."
  - "Tests still check what they say: `refAt`, `headBranch` and `syncIsAncestor` in the fabric rig now read through the `gitrepo` code under change. Settle whether any assertion now checks that code against itself or passes where it failed before, including the absent-ref shortcut and the error cases folded into `false` or empty."
  - "Parity tests and fallbacks: for each new in-process read, settle whether a test reaches the in-process path (not only the git fallback) and whether the fallback conditions its comments claim are exercised."
  - "Comments, package doc and commit messages: check each claim about which reads run in process and when git answers against the code, including `doc.go`, the file headers and `IsAncestor`'s doc."
---

Seeded from the decision record and a first look at the committed diff; no verdict is implied by any entry.
The record's Scope, Decisions and Acceptance criteria sections are empty, so its Goal section is the answer key.
