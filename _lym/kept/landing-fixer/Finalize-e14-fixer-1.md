verdict: fixed

## Parent changes

## Fixes

- d707490bf — `TestDobby_ReexecsOntoAReplacedBinary` in `internal/beamcli` started a real dobby, which started the hub's board pusher as a detached process that outlived SIGTERM and the package, so the leak check failed `internal/beamcli` outside any test; the test now starts the dobby with `FABRIC_SKIP_PUSH=1`, so no pusher starts. Tier 2 on `./internal/beamcli` passes: 340 passed, 0 failed, no process left running.
