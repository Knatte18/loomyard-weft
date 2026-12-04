# Landing lock: no full rerun on a repeat failure, pattern tests before Finalize

`landing-lock-rerun-waste` · Task · enhancement, landing, gate, pattern · running · Code-Burler-Review

## Seen (2026-12-03, landing queue on main)

Eleven runs stood at Finalize at once, and each waited on the parent lock for up to 30 minutes.
`farm-dotnet-exec-denied` held the lock from 19:51 to 20:12 UTC+1 on one failure, from its trace:

- Its batch gate failed at 20:01 on `cmd/lym` `TestTierTags_OneTierPerTestFile`:
  `internal/gatecli/farmdotnet_integration_linux_test.go` named tier1 and tier2 after the merge with main.
- landingshed logged "the verify failed in its test runs; it runs once more on the same head before any fixer"
  and ran the whole finalize verify again, ten more minutes under the lock, to the same deterministic failure.
- Only then did it free the lock for the fixer.

`TestTierTags_OneTierPerTestFile` checks every test file of the repository, but it lives in `cmd/lym`,
so a run's own diff-scoped gates before Finalize never run it unless the diff reaches `cmd/lym`;
the run met it first at landing, under the lock.

## Idea

- Before the same-head rerun, rerun only the failed tests, not the whole verify;
  free the lock for the fixer at once when they fail again.
- Run the repository-wide pattern tests, such as `TestTierTags_OneTierPerTestFile`,
  in a run's own gate whatever packages its diff reaches, so they fail before Finalize takes the lock.
