verdict: fixed

## Parent changes

## Fixes

- fd7406aba — `internal/proc` `TestCapProcessMemory_KillsARunawayChildInTheScopeAndTheProcessLivesOn` failed in the local re-run of the tests the farm skipped: `journalctl` was killed at `OOMKillsInCgroup`'s fixed 10-second bound while the host ran the other heavy tests, and the test took 10.85s. Alone it passes in 3.28s. The test now reads the journal through an unexported seam, `oomKillsInCgroupWithin`, with a one-minute bound. The production bound stays 10 seconds and the test's assertions are unchanged. The commit carries a `Loosened-Check` trailer for the widened bound. The task branch does not touch `internal/proc`. The test passes alone through the tier-2 gate, and so do all 104 tests of the package.
