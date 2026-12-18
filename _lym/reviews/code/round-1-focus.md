---
round: 1
focus:
  - "internal/gitrepo/gogit.go refsWithoutLockFiles: does hiding `.lock` files in ReadDir fix the root cause the record names (an empty loose ref file failing the branch listing), or only one cause? Settle whether an empty ref file that is not a `.lock` file, for example one a git process creates directly, can still fail BranchRefs, and whether the record's idea (retry or for-each-ref) is met or departed from without a recorded reason."
  - "gogit.go ReadDir filter: check the path match on refs and its subdirectories on all platforms (billy path separators, a path with a leading './' or trailing slash), that `entries[:0]` filtering in place is safe for the returned slice, and that the wrapped filesystem still satisfies every billy interface go-git's dotgit needs (for example Chroot, Capabilities, a type assertion that the embedding now hides) for linked worktrees as well as plain checkouts."
  - "gogit.go: does the wrapper reach every storer path that lists refs (BranchRefs, TagRefs, other ref iterations, packed-refs interplay), or only the one the test covers? Look for callers that open go-git through another route than openGoGitWithUnvalidatedBranchConfig."
  - "reportreads_integration_test.go: does the lock-file test fail without the fix, does it check what its name says, and are t.Cleanup removals inside the loop correct given the test's directory handling? Judge test economy of folding it into the existing BranchRefs case."
  - "Comments in doc.go and gogit.go: the claims about git's lock-file behavior and that no valid ref name ends in .lock must be accurate; check comment-convention compliance and that the file header and doc.go bullet agree."
  - "Commit messages and scope: the decision record has empty Scope, Decisions and Acceptance sections; check that the diff stays within the Goal and that commit messages state any departure from the record's idea."
---

Seed focus for round 1 over the three changed files in internal/gitrepo.
