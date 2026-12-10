verdict: fixed

## Parent changes

## Fixes

- `50da592b7` fixes `TestAmend_RefusesWhatItCannotRead` in `internal/driftcli` and the failure of `internal/gatecli` outside any test. Both had one cause: since the parent's stencil seed pass started the board's detached pusher after its commit, the first lym command in a fresh hub copy left a `lym loom pusher` working in `_bolt`. In `TestAmend_RefusesWhatItCannotRead`, that pusher wrote into `_bolt` while the temp dir was being removed (`unlinkat .../_bolt: directory not empty`). In gatecli, it outlived a farm hub and failed the package's leftover-process check. The new `tmuxkit.KillPushersOnCleanup` kills every pusher working under a directory, along with its process group, and waits up to ten seconds for it to exit. Every driftcli and gatecli test that copies a hub registers it right after the copy, so it runs before the hub's removal. No assertion was loosened. `lym gate test --upto 2` over `internal/testkit`, `internal/testkit/tmuxkit`, `internal/driftcli` and `internal/gatecli` passed: 1382 passed, 0 failed, 3 skipped, one of them for `node` missing on this machine.
