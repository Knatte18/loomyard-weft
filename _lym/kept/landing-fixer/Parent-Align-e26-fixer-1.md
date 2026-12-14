verdict: fixed

## Parent changes

- 87eb95633 Hub view: actions, header, farm panel, other-machine runs and dev mode — no conflict with the record. The new farm panel (`internal/hubview/farm.go`) shows `farmlisten.State.DownReason`, which on this branch already carries the release and build down reasons of D5, so the panel names the two builds, the missing verified release, the dev build or a refused release as D5 asks. The panel's switches run `lym gate farm throttle` and `lym config gate` alone; it never starts the farm, sends a binary or touches a pin or release, so D4's swap, pin and repin paths stay as the record states them.
- 87eb95633's move of the farm throttle record into `internal/gateslot` (`FarmThrottle`, `ReadFarmThrottle`) and `gatecli.FarmMachinesOfHub` — no conflict. It touches no release, pin or start-script code, and the merged `internal/gatecli` vets and passes tier 1.
- 87eb95633's `internal/testkit/sshkit` and the `isolatedSSH` rewrite in `internal/gatecli/pair_integration_linux_test.go` — no conflict. The merge kept both the `releasekit` and `sshkit` imports, and the start-script tests of D4 and D5 pass on the merged tree.
- 87eb95633's PATTERN edits (`PATTERN-cli-cobra`, `PATTERN-config-layers`, `PATTERN-daemon-wakeups`, `PATTERN-github-auth`) — no conflict. None changes `pattern/PATTERN.md`, so the headroom the PATTERN-lym-release decision measured is unchanged.
- 28dabdb57 Test the hub view's pull-request read end to end — no conflict; it touches no farm, release or gate-farm code.
- Gate on the merged tree: `lym gate test --upto 1` over `internal/gatecli`, `internal/hubview`, `internal/viewcli`, `cmd/lym`, `internal/farmlisten`, `internal/gateslot` and `internal/testkit/sshkit` passed 2607, failed 0. The same over `internal/farmserve`, `internal/farmwire` and `internal/heddleengine` passed 562, failed 0. The skipped tests lack a program or host capability, such as cargo or node, or run only outside a farm run.

## Fixes
