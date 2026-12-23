# Plan: One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH

## Batches

- `01-tailnet-node-id`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/clitree_test.go`, `internal/pattern/overview_test.go`, `lymnet/tailnet/status.go`
  - Pattern departures: none
- `02-encrypted-peer-link`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/farmwire/conn.go`, `lymnet/farmwire/messages.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/meeting_integration_test.go`
  - Pattern departures: none
- `03-one-slot-pool`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmpeerlink_integration_linux_test.go`, `internal/gatecli/farmrun_integration_linux_test.go`, `internal/hubview/farm.go`, `internal/lymdirs/dirs.go`, `internal/peercli/approve.go`, `internal/peercli/cli.go`, `internal/peercli/cli_test.go`, `internal/peercli/verbs.go`, `internal/viewcli/farm.go`, `lymnet/farmserve/link.go`, `lymnet/farmserve/modes.go`, `lymnet/farmserve/provision.go`, `lymnet/farmserve/rig_test.go`, `lymnet/farmserve/scheduler.go`, `lymnet/farmserve/scheduler_test.go`, `lymnet/farmserve/serve.go`, `lymnet/netdirs/netdirs.go`, `lymnet/peerengine/ramroot.go`, `lymnet/peerengine/start_test.go`, `lymnet/testkit/farmkit/farmkit.go`, `lymnet/testkit/farmkit/probes.go`
  - Pattern departures: none
- `04-join-with-a-role`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/cli.go`, `internal/peercli/join.go`, `internal/peercli/join_test.go`, `internal/peercli/start.go`, `lymnet/farmserve/unitstarts.go`, `lymnet/testkit/farmkit/systemd.go`, `lymnet/testkit/farmkit/testdata/systemd.txt`
  - Pattern departures: none
- `05-role-decides-runs`: done after 2 attempt(s)
  - Files changed outside its targets: `internal/farmlive/ownuser_integration_linux_test.go`, `internal/gatecli/farm_test.go`, `internal/gatecli/farmpeer.go`, `internal/machinecli/start.go`, `internal/machinecli/start_test.go`, `internal/peercli/cli.go`, `internal/peercli/cli_test.go`, `internal/peercli/join.go`, `internal/peercli/list.go`, `lymnet/farmcore/peers.go`, `lymnet/farmserve/connection.go`, `lymnet/farmserve/dial.go`, `lymnet/farmserve/peers.go`, `lymnet/farmserve/serve.go`, `lymnet/farmserve/sshd_integration_linux_test.go`, `lymnet/farmserve/units.go`, `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/policy.go`, `lymnet/peerengine/start.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/discovery_test.go`, `lymnet/testkit/farmkit/peers.go`
  - Pattern departures: none
- `06-leave-block-and-forget`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/sandbox_coverage_test.go`, `internal/gatecli/farmpeerlink_integration_linux_test.go`, `internal/peercli/approve.go`, `internal/peercli/cli.go`, `internal/peercli/verbs.go`, `lymnet/farmserve/connection.go`, `lymnet/farmserve/peers.go`, `lymnet/farmserve/unitstarts.go`, `lymnet/peerengine/join.go`, `lymnet/peerengine/record.go`, `lymnet/peerengine/setuprecord.go`
  - Pattern departures: none
- `07-peers-learned`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/hubfacts.go`, `internal/boardengine/userstep.go`, `internal/creelengine/crossmachine.go`, `internal/farmlive/peerservice_integration_linux_test.go`, `internal/gatecli/farm_test.go`, `internal/gatecli/farmchoice.go`, `internal/gatecli/farmpeerlink_integration_linux_test.go`, `internal/gatecli/farmrun_integration_linux_test.go`, `internal/gatecli/farmssh.go`, `internal/hubview/farm.go`, `internal/machinecli/start_test.go`, `internal/peercli/approve.go`, `internal/peercli/block.go`, `internal/peercli/cli.go`, `internal/peercli/cli_test.go`, `internal/peercli/join.go`, `internal/peercli/join_test.go`, `internal/peercli/link.go`, `internal/peercli/list.go`, `internal/peercli/start.go`, `internal/peercli/terminal.go`, `internal/viewcli/farm.go`, `lymnet/farmcore/peers.go`, `lymnet/farmserve/link.go`, `lymnet/farmserve/modes.go`, `lymnet/farmserve/peerservice.go`, `lymnet/farmserve/peerservice_test.go`, `lymnet/farmserve/ramroot_test.go`, `lymnet/farmserve/rig_test.go`, `lymnet/farmserve/runsession_integration_linux_test.go`, `lymnet/farmserve/serve_test.go`, `lymnet/farmserve/sshd_integration_linux_test.go`, `lymnet/farmwire/messages.go`, `lymnet/netdirs/netdirs.go`, `lymnet/peerengine/block.go`, `lymnet/peerengine/dirs.go`, `lymnet/peerengine/join.go`, `lymnet/peerengine/linkline.go`, `lymnet/peerengine/offer.go`, `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/pending.go`, `lymnet/peerengine/policy.go`, `lymnet/peerengine/ramroot_test.go`, `lymnet/peerengine/record.go`, `lymnet/peerengine/setup.go`, `lymnet/peerengine/setuprecord.go`, `lymnet/peerengine/start.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/meeting.go`, `lymnet/peerservice/meeting_integration_test.go`, `lymnet/tailnet/status.go`, `lymnet/testkit/farmkit/peers.go`, `lymnet/testkit/farmkit/probes.go`
  - Pattern departures: none
- `08-peers-placement`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farm_test.go`, `internal/peercli/list.go`, `lymnet/farmcore/peers.go`
  - Pattern departures: none
- `09-join-round-and-release-key`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/cli.go`, `internal/peercli/cli_test.go`, `internal/peercli/join.go`, `internal/peercli/join_test.go`, `lymnet/peerengine/join.go`, `lymnet/peerengine/learn.go`, `lymnet/peerengine/start.go`, `lymnet/peerengine/start_test.go`
  - Pattern departures: none
- `10-join-over-ssh`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/block.go`, `internal/peercli/cli.go`, `internal/peercli/join.go`, `internal/peercli/join_test.go`, `internal/peercli/link.go`, `internal/peercli/list.go`, `lymnet/farmcore/peers.go`, `lymnet/farmserve/peers.go`, `lymnet/netdirs/netdirs.go`, `lymnet/peerengine/block.go`, `lymnet/peerengine/learn.go`, `lymnet/peerengine/record.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/discovery_test.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/meeting.go`
  - Pattern departures: none
- `11-wsl-status-feed`: done after 2 attempt(s)
  - Files changed outside its targets: `internal/peercli/cli_test.go`, `internal/peercli/join.go`, `internal/peercli/start.go`, `internal/peercli/start_test.go`, `lymnet/farmserve/modes.go`, `lymnet/netdirs/netdirs.go`, `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/setup.go`, `lymnet/peerengine/setuprecord.go`, `lymnet/peerengine/start.go`, `lymnet/peerengine/windowssetup.go`, `lymnet/peerservice/discovery.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerservice/link.go`, `lymnet/peerservice/meeting_integration_test.go`
  - Pattern departures: none
- `12-orch-trust-per-machine`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/peerservice/mail.go`, `lymnet/testkit/netkit/machinemail.go`
  - Pattern departures: none
- `13-peer-list-both-ways`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/list.go`
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/internal/viewcli.TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds (test)
    internal/viewcli/farm_linux_integration_test.go:93: lym gate farm pair --ssh ssh://lymfarm@127.0.0.1:34557 = exit 1, <nil>, {"error":"gate farm pair: this machine has not joined, so no tier run of the hub leaves it; way forward: the operator runs `lym peer join` on this machine from a shell outs...
Full log: /home/knatte/Code/loomyard-LYMHUB/peer-join-and-roles/.lym/verify/verify-17.log
Cards whose commits touched a failing package: 13-peer-list-both-ways
```

- `c62aaa236ef45e0807f117fbf7959d2e7e58e41f` fix: join the machine before the farm panel test pairs a farm machine
