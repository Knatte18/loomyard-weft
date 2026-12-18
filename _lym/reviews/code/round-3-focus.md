---
round: 3
focus:
  - "internal/gitexec/remoteurl.go#ConfiguredRemoteURL, called by resolvePushDestination in internal/gitrepo/pushdestination.go: can any path from it start git, including a config cache miss, the `git config --list` fallback in internal/gitexec/repoconfig.go and the first-read `git var GIT_CONFIG_SYSTEM` lookup? Do its doc and internal/gitexec/doc.go match the code, and does RemoteURL still fall back to git for its other callers?"
  - "internal/dotgit (configparse.go, config.go, worktrees.go): the parent ruled on 2026-12-18 that the parse cache is bounded to one call, a per-call cache passed into ListConfig and readRepositoryConfig instead of a package-level map. Does the code do that, and do the docs in internal/dotgit, internal/gitexec/doc.go and _lym/landing/summary.md still promise a parse kept across calls?"
  - "_lym/landing/summary.md, section Result: does it say the before figures are recorded baselines that other landings may have moved, and account for the cut of 11,325 processes exceeding the 10,807 lookups the study counted, without claiming a cause the run cannot show?"
---
