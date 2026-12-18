---
round: 1
focus:
  - "lymnet/peerengine/login.go and setup.go: does the root-owned install script take only a binary signed by the farm's trusted key, verify before installing, swap atomically, and run nothing else? Does it grant no more than the existing forced-command login (stdin handling, path quoting, temp-file permissions, key-restricted options)?"
  - "lymnet/farmlisten/deploy.go and internal/gatecli/farmdeploy.go: does the caller-side flow copy the verified release, start the server, check within a bounded time that it starts, accepts the peer link and reports its release, and on failure copy back the kept previous release and start the server on it? Check every failure branch, including the swap-back itself failing, a timeout, and the previous release missing."
  - "Failed-release handling: is the failed release and swap back posted to the hub's orch as a status line, and is the rule that no release older than or equal to the failed one is pushed to that farm again persisted and enforced on every push path (update.go, accept.go, run.go)?"
  - "Scope against the decision record: are docs/gate-farm.md and pattern/PATTERN-lym-release.md updated to describe the caller-driven update and swap back, and do they match the code? Is the file/dir additions in lymdirs, netdirs and peerengine/dirs.go consistent with existing conventions?"
  - "Tests in internal/farmlive and releaseprobe integration: were TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn and TestAProbedReleaseIsInstalled extended (not duplicated) with a release whose server starts but fails the caller's check, and an unsigned one? Do they still assert what their names say, and is test economy respected?"
  - "Commit messages, comment conventions and any loosened checks or changed existing behavior in farmlisten/update.go, accept.go and run.go and setup_integration_test.go."
---

Seed focus drawn from the decision record's Goal and the diff's file list.
