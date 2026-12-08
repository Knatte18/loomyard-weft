---
round: 1
focus:
  - "internal/gitrepo/gogit.go, lock scope: does every object access go through the shared store's lock? Check for go-git values that load lazily and escape readGoGit (commit parents and trees, tree walks, iterators, blob readers), and for any direct use of a go-git repository or storer that bypasses the helper."
  - "internal/gitrepo/gogit.go and its callers: can a read callback re-enter readGoGit for the same common directory, directly or through another Repo, and deadlock on the non-reentrant lock? Can a callback hold the lock across a subprocess or other slow work?"
  - "internal/gitrepo/gogit.go, staleness: does the pack-set comparison with the not-found retry cover every way a kept index or cache goes wrong (fetch, repack, gc, a pack deleted during a read, alternates, a repository removed and recreated at the same path)? Do errors other than not-found surface that a fresh storage would not have?"
  - "internal/gitrepo/gogit.go, store identity and lifetime: is the common-directory key right for main checkouts, linked worktrees, symlinked paths and the .git file forms, does each handle still read its own HEAD, refs, config and index, and what do kept stores cost long-lived processes and the test binary (memory, open files)?"
  - "internal/gitrepo/gogit_test.go: would the new steps fail if sharing or the pack-set rebuild were removed? Did any assertion that existed at the review base get weaker, including the reindex-count steps?"
  - "Scope against the board entry: it asks for a profile, an event-driven dobby and no work on an unchanged tick, while the diff changes only gitrepo object reading. Settle which asks the diff meets, which it does not, and whether the change description's account of the loop's existing wake behaviour holds against internal/dobbyengine/loop.go."
  - "_lym/landing/summary.md and the commit message: check each measured figure and improvement claim for a sign its command reached the changed path, and check the Merge danger blast radius against every caller of gitrepo that now reads through a shared, serialized store. Check whether a Root-Cause trailer is owed."
  - "pattern/PATTERN-gitrepo-client-boundary.md and internal/gitrepo/doc.go: do the text and changed comments match what the code does, and do they follow the repository's rules for pattern and doc changes?"
---

Seeded from the decision record, the range's diff stat, its commit message and the change description.
The code diff itself has not been reviewed.
