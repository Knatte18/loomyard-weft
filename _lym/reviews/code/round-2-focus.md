---
round: 2
focus:
  - "internal/gitrepo/pushdestination.go resolvePushDestination and internal/gitexec/remoteurl.go RemoteURL: settle whether any path of gitrepo now starts git other than through gitrepo's own runners (runChecked and kin) or a pinned //gitexec:raw site, as PATTERN-gitrepo-client-boundary requires, and whether cmd/lym/gitrepoboundary_test.go still pins every gitrepo method that runs git."
  - "internal/dotgit/worktrees.go readRepositoryConfig, internal/dotgit/configparse.go and internal/dotgit/config.go: settle whether ListWorktrees and Geometry.ProgramPaths still answer for every repository config git accepts (a tab inside an unquoted value, a NUL byte), while ListConfig still leaves unsupported files to git, and whether a test covers it."
  - "internal/gitexec/remoteurl.go remoteURLFromConfig: settle whether a remote defined only by a legacy .git/remotes/<name> or .git/branches/<name> file is answered as git answers it, and whether RemoteURL's doc comment matches its behavior."
  - "_lym/landing/summary.md sections Result and Merge danger: settle whether the before figures are described as what they are, whether the cut claimed is explained against the lookups the study counted, and whether the named blast radius covers every package whose behavior the diff changes."
---

Judged from round 1. Focus entries name where to look and which question to settle; they do not limit what the reviewer may raise.
