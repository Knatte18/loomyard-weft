---
round: 1
focus:
  - "internal/gatecli/pair.go `startScriptRun`: settle whether the fetch-first path runs only when the installed build differs, the farm's update record does not name the hub's SHA-256, and no server holds the install lock, and whether every branch (fetch fails, digest mismatch, fetched probe fails or machine-fails, install fails) falls through to the installed or previous server instead of stopping or leaving `$partial` behind."
  - "internal/gatecli/pair.go `unlocked` and `install_fetched`: settle whether the lock is released before `exec` of the server, whether fd 9 leaks into the exec'd server, and whether a failed `mv` between the two moves can leave no installed server."
  - "internal/gatecli/pair.go `probe` and `probe_or_stop`: settle whether the changed return-code contract (0, 1, 2) keeps the old stop-on-machine-failure behavior for the installed and previous servers and for the later fetch, and whether the final `stop` messages name the right cause on each path."
  - "internal/gatecli/pair.go `pruneFarmServers` with the call in `internal/gatecli/farmssh.go` `startFarmOverSSH`: settle whether a build a connected or still-fetching farm runs can be removed, what `inUse` holds when `live` is false, whether a prune failure stays a warning, and whether the prune also removes non-build files in the hub's farm directory."
  - "Scope against the decision record's Goal: settle whether the diff does both asked changes (send the caller's build when the installed one differs and was not refused, and prune builds not in use) and nothing beyond them."
  - "docs/gate-farm.md, `internal/gatecli/farmdoc.go` and the `Long` help texts in `pair.go` and `farmssh.go`: settle whether each describes the same start order and prune rule as the script and Go code now implement, and whether the docs the repository's constraints name for this kind of change land in the diff."
  - "Tests in `internal/gatecli/farm_test.go` and `pair_integration_linux_test.go`: settle whether the new cases cover the fixed-build-over-failing-installed path and the prune, whether the `Loosened-Check:` trailer's widened assertion in `TestStartScript/ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted` is justified by the lock-file cause it names, and whether any new test duplicates an existing one."
---

Seeded from the decision record's Goal and the range's diff; the record's other sections are empty, so the Goal and its added entries are the measuring stick.
