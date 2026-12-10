verdict: fixed

## Parent changes

## Fixes

- `50da592b7` fixes `TestAmend_RefusesWhatItCannotRead` in `internal/driftcli` and the failure of `internal/gatecli` outside any test. Both had one cause: since the parent's stencil seed pass started the board's detached pusher after its commit, the first lym command in a fresh hub copy left a `lym loom pusher` working in `_bolt`. In `TestAmend_RefusesWhatItCannotRead`, that pusher wrote into `_bolt` while the temp dir was being removed. In gatecli, it outlived a farm hub and failed the package's leftover-process check. The new `tmuxkit.KillPushersOnCleanup` kills every pusher working under a directory, along with its process group, and waits up to ten seconds for it to exit. Every driftcli and gatecli test that copies a hub registers it right after the copy. No assertion was loosened.
- `03ce749c0` fixes `TestTierPurity_UntaggedTestsSpawnNothing` in `cmd/lym`, which failed on the seven tier1 files that `50da592b7` made reference a `tmuxkit` export. `KillPushersOnCleanup` scans `/proc` and kills processes and starts no server, so each of those files gets an `allowedTmuxkitOutsideTmuxTier` entry saying so, the same as the existing `ProcState` and `Pids`/`ProcCwd` entries. `lym gate test --upto 2 ./cmd/lym` passed: 526 passed, 0 failed.
