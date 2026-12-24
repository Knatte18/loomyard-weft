The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-carried-farm-runs/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/peercli.TestPeerVerbs/a_link,_a_forget,_a_block_and_a_leave_keep_the_relay_key_lines_in_step_and_leave_a_foreign_line:
internal/peercli/cli_test.go:445: authorized keys after an own-user link = "ssh-ed25519 AAAAforeign operator@laptop\n"; want "ssh-ed25519 AAAAforeign operator@laptop\nrestrict,command=\"PATH='/usr/bin:/bin' '/opt/operator/lym' peer link septim\" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINa2qUpX7xn6yy...
internal/peercli/cli_test.go:451: authorized keys after the peer says it serves as its own user again = "ssh-ed25519 AAAAforeign operator@laptop\n"; want "ssh-ed25519 AAAAforeign operator@laptop\nrestrict,command=\"PATH='/usr/bin:/bin' '/opt/operator/lym' peer link septim\" ssh-ed25519 AAAAC3Nza...

github.com/Knatte18/loomyard/internal/gatecli.TestListener/AFarmThatNamesNoPeerIsRefusedNamingTheStart:
internal/gatecli/farm_test.go:379: Farm() error = the farm connected on farm-one names no peer, as one of an earlier build does; way forward: it takes runs once it runs this hub's build, which happens when a newer signed release reaches the farm machine, or the operator's newer `lym` is installe...

github.com/Knatte18/loomyard/internal/gatecli.TestFarmPair:
internal/gatecli/pair_integration_linux_test.go:182: gate farm pair = exit 1, <nil>, {"error":"gate farm pair: start the farm listener: farmlisten: cannot listen on the socket /srv/lf/afqf/tmp/lym-1001/rc1o9/TestFarmPair3683374499/001/container/warp-bare-LYMHUB/_bolt/.lym/farm/farms.sock: listen...

github.com/Knatte18/loomyard/internal/gatecli.TestFarmListenAuthenticatesTheFarm:
internal/gatecli/farm_integration_linux_test.go:119: timed out waiting for gate status to show what the test waits for; last output: {"draining":false,"farm":{"bind_cause":"farmlisten: cannot listen on the socket /srv/lf/afqf/tmp/lym-1001/rc1o9/TestFarmListenAuthenticatesTheFarm1314666916/001/co...
e socket path stays within 108 bytes","up":false},"held":[],"in_hub":true,"ok":true,"slots":2,"waits":[]}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
