The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/risk-peer-key-files/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmlive.TestAFarmUsersServerFollowsTheReleaseItsOwnMachineHolds:
internal/farmlive/ownfarmserver_integration_linux_test.go:235: the record of the failed release did not happen
internal/farmlive/ownfarmserver_integration_linux_test.go:138: logins ["release-install" "start" "stop" "start" "stop"]; start log:
time=2026-12-26T19:38:01.066+01:00 level=WARN msg="farmserve: serving with no RAM root; way forward: run `lym peer start` in the farm machine's distribution, then run lym-farm-setup.cmd it prints as administrator, which mounts the RAM root for the farm user, then end this server as the farm user...
time=2026-12-26T19:38:01.173+01:00 level=WARN msg="farmserve: refused a farm connection" trace=482b2df467b19579 err="farmserve: read the line a farm connection opens with: EOF"
time=2026-12-26T19:38:04.783+01:00 level=WARN msg="farmserve: serving with no RAM root; way forward: run `lym peer start` in the farm machine's distribution, then run lym-farm-setup.cmd it prints as administrator, which mounts the RAM root for the farm user, then end this server as the farm user...
time=2026-12-26T19:38:07.525+01:00 level=WARN msg="farmserve: serving with no RAM root; way forward: run `lym peer start` in the farm machine's distribution, then run lym-farm-setup.cmd it prints as administrator, which mounts the RAM root for the farm user, then end this server as the farm user...
time=2026-12-26T19:38:07.723+01:00 level=WARN msg="farmserve: refused a farm connection" trace=7030098443753956 err="farmserve: read the line a farm connection opens with: EOF"
time=2026-12-26T19:38:09.953+01:00 level=WARN msg="farmserve: put the previous binary back, since the updated server's start probes failed" trace=950c8f4ad97d1585 err="farmserve: the machine failed a start probe: -test-fail-start names this build"
time=2026-12-26T19:38:10.377+01:00 level=WARN msg="farmserve: serving with no RAM root; way forward: run `lym peer start` in the farm machine's distribution, then run lym-farm-setup.cmd it prints as administrator, which mounts the RAM root for the farm user, then end this server as the farm user...

gate test: failed runs: tier5 (exit 1); the exit code is tier5's
