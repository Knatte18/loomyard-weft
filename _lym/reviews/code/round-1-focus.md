---
round: 1
focus:
  - "internal/dotgit/config.go, configparse.go, wildmatch.go: does the in-process config read give the same answer as git for include, includeIf (gitdir, gitdir/i, onbranch, hasconfig:remote.*.url), relative include paths, include depth limits, precedence across system/global/local/worktree scopes, and multi-valued keys? Check each against config_git_test.go: does that test compare with real git for each case, or only some?"
  - "internal/gitexec/repoconfig.go and remoteurl.go: does the per-call cache of config across a repository's worktrees stay valid for the life of one call only, and is it dropped or bypassed after any config write by git? Does remote URL resolution cover url.<base>.insteadOf and pushInsteadOf, remotes defined by path or name, and the worktree's own config (extensions.worktreeConfig) as git does?"
  - "Scope against the answer key: do all config writes and network calls stay with git? Look for any call site of `git config --list` or `git remote get-url` left in internal/gitexec, internal/gitrepo, and internal/gitkit, and for any other caller that bypasses the new in-process path (hostgate.go, confine.go, pushdestination.go)."
  - "internal/dotgit/worktrees.go: a large rewrite. Does the behaviour stay the same for linked worktrees, bare repositories, commondir and gitdir files, and error cases? Is there test coverage for the changed paths?"
  - "Measure: does the change or its docs (docs/research/test-git-call-sources.md, docs/overview.md, docs/research/README.md) quote git-call or process counts from `lym gate report` package_costs for the seven packages? Check that any quoted figure is measured on the changed path, and is not given in wall seconds."
  - "Repository rules: the PATTERN edits (gitrepo-client-boundary, leaf-packages), the removed line in cmd/lym/gitrepoboundary_test.go, and the dotgit/gitexec doc.go changes. Do the declared PATTERN changes match what the code does? Are the import boundaries and leaf-package rules still met, and were no checks loosened? Check comment conventions and commit messages too."
---

Round 1 seed. The decision record has an empty body apart from the Goal, so the answer key is the Goal section.
The largest risk is a read in process that differs from git's answer. Cache invalidation and leftover call sites come next.
