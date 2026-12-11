---
round: 2
focus:
  - "internal/gitrepo/merge.go (mergeWithoutCommit's diff --cached --quiet), gitrepo.go (the files commit, CommitEmpty, StageAllAndCommit) and reset.go (diff --cached --quiet HEAD): with the confined child now running -c diff.ignoreSubmodules=all, does each index-versus-HEAD probe still see a staged gitlink-only change, so commits and squash landings of a submodule bump are not skipped or misclassified? Also settle whether NewPathsIn's diff --cached --diff-filter=A and ConflictedFiles' diff --diff-filter=U are affected."
  - "internal/gitexec/confine_unix_test.go TestRun_EntersNoRepositoryTheCallDoesNotName: does the test turn red if any one of the three confinement keys (safe.bareRepository=explicit, diff.ignoreSubmodules=all, submodule.recurse=false) is dropped from fixedOverrides?"
---

Both entries target the code the round-1 fixes touch.
