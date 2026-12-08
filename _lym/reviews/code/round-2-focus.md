---
round: 2
focus:
  - "internal/gitrepo/gogit.go, syncPacks: when building the pack index fails, is the partial index dropped so that no later read through the shared store trusts it, and does a later read build it again?"
  - "internal/gitrepo/gogit.go, readGoGit: over a failed index build, do reads that need no object still succeed, and does every read that looked up an object report the index error rather than not-found or absent, including through callers such as SHAExists that fold errors into false?"
  - "internal/gitrepo/gogit_test.go: does a test fail if the not-found retry in readGoGit (a pack written while a read runs) is removed, and do the stale-index tests in gogit_test.go and parity_test.go check what their names, comments and messages state?"
  - "_lym/landing/summary.md: are its claims about CPU effect, measurements and the memory a kept object store holds borne out by the code on the branch?"
---

The entries point at the failure paths of the shared object store, the tests that cover them and the change description's claims.
