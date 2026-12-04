# loomcli: give each driving-surface smoke scenario its own account state

`TestSmokeStatusStrandAcrossDriverSeeds` failed intermittently in full `internal/loomcli` runs.
Its `loom step`, `shed step` and `loom start` calls hung until their 60-second timeout,
each printing `lym: launch held until an account has room; A [1], ... 2 sessions run or are reserved on it, the most an account without one takes`.
The subtests that ran after a hung call then failed as a consequence, such as the resume that found no driver to wake.

## Cause

The test's `lym` subprocesses inherited the package-wide `XDG_STATE_HOME` and the operator's own `HOME`.
So every launch in the package was admitted against one machine-wide session ledger, on account 1, whose login the real home holds.
Each providerless launch reserves a session there, and the reservation stays open for ten minutes.
While no rate is measured on the account, it admits at most `claude.pacing.fallback_cap` (2) open reservations and active launches.
Once other tests' failed launches held two, a fresh launch from this test waited for account room, asking again every 15 to 60 seconds, past the verb's timeout.
When the test ran alone, or before other tests had reserved, it passed, which is why reruns of the same head passed.

## Change

Each of the four scenarios now runs its verbs with `loggedInAccountEnv`: a fresh home holding a logged-in account 1, and a state directory of its own.
The ledger that admits a scenario's launches then holds only that scenario's worktree reservation, below the cap.
`internal/loomcli/smoke_driverstrand_test.go` already isolates its starts the same way.
No production code changes.

## Design decisions

- The fix isolates the test's state rather than turning `claude.pacing` off in the fixture config.
  Turning pacing off would still leave the test's launches reading the operator's home and the package's shared ledger.
- The changed test passes on the merge base's production code by construction, since the defect lived in the test's environment.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
