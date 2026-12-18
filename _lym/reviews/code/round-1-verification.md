---
round: 1
entries:
  - key: gitrepo-push-destination-unpinned-git-spawn
    status: closed
    finding: F1
    reason: "Commits aa76cfeb9 and 2dbafbd13 add gitexec.ConfiguredRemoteURL, which reads in process and never spawns, plus ErrRemoteURLNeedsGit; resolvePushDestination calls it and falls back to r.runChecked(remote get-url --push), or asks git through the runner at once on a wrapped handle; resolvePushDestination is back in gitrepoPinnedRunBoundMethods."
---
