# Plan: closed area Stage 1 — supervisor, Landlock ABI 9 ruleset, attach client, in-area engines, token and relay

## Batches

- `01-lymtemp-area-root`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/lymtemp/area_root.go`
  - Pattern departures: none
- `02-area-file`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areaengine/file.go`, `internal/areaengine/ruleset.go`, `internal/areaengine/ruleset_test.go`
  - Pattern departures: none
- `04-area-restrict`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areaengine/env.go`, `internal/areaengine/kernel.go`, `internal/areaengine/openbeneath_linux_test.go`, `internal/areaengine/restrict_filter_linux.go`, `internal/areaengine/restrict_linux.go`
  - Pattern departures: none
- `07-supervisor-protocol`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areaengine/client.go`, `internal/areaengine/client_linux_test.go`, `internal/areaengine/hostprocesses_linux.go`, `internal/areaengine/hostprocesses_linux_test.go`, `internal/areaengine/protocol.go`, `internal/areaengine/protocol_linux.go`, `internal/areaengine/record.go`, `internal/testkit/prockit/prockit.go`, `internal/testkit/prockit/testdata/SOURCES.md`, `internal/testkit/prockit/testdata/locks.txt`
  - Pattern departures: none
- `09-proc-area-scopes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areaengine/export_test.go`, `internal/areaengine/launcher_linux.go`, `internal/areaengine/protocol.go`, `internal/areaengine/supervisor.go`, `internal/areaengine/supervisor_linux.go`, `internal/areaengine/supervisor_test.go`, `internal/proc/areacapper.go`, `internal/proc/areacapper_linux_test.go`, `internal/proc/export_linux_test.go`, `internal/proc/memorycap_area_linux.go`, `internal/proc/memorycap_linux.go`, `internal/proc/processscope_linux.go`, `internal/proc/processscope_parse_linux_test.go`
  - Pattern departures: none
- `12-area-cli-start`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/sandbox_coverage_test.go`, `internal/areacli/area_test.go`, `internal/areacli/beneath_linux.go`, `internal/areacli/cli.go`, `internal/areacli/cli_test.go`, `internal/areacli/geometry.go`, `internal/areacli/hub.go`, `internal/areacli/init.go`, `internal/areacli/inside.go`, `internal/areacli/outside.go`, `internal/areacli/probe_linux_test.go`, `internal/areacli/show.go`, `internal/areacli/start.go`, `internal/areacli/stop.go`, `internal/areacli/testmain_test.go`, `internal/shuttleengine/claudeengine/hostinstall.go`, `internal/shuttleengine/codexengine/hostinstall.go`, `internal/shuttleengine/hostinstall.go`, `internal/shuttleengines/hostinstalls.go`
  - Pattern departures: none
- `14-reed-area-boot`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubgeom/areaboot.go`, `internal/reedengine/spawnargv.go`
  - Pattern departures: none
- `15-area-memory-caps`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areacli/area_test.go`, `internal/areacli/probe_linux_test.go`, `internal/areaengine/area.go`, `internal/areaengine/capadmission.go`, `internal/areaengine/capmemory_linux.go`, `internal/areaengine/capper.go`, `internal/areaengine/supervisor.go`, `internal/areaengine/supervisor_linux.go`, `internal/proc/memorycap_linux.go`, `internal/proc/processscope_linux.go`, `internal/testkit/prockit/prockit.go`, `internal/testkit/prockit/testdata/SOURCES.md`, `internal/testkit/prockit/testdata/cgroup-area-attach-scope.txt`, `internal/testkit/prockit/testdata/cgroup-area-supervisor-scope.txt`, `internal/testkit/prockit/testdata/stat-chain-cat.txt`, `internal/testkit/prockit/testdata/stat-chain-claude.txt`, `internal/testkit/prockit/testdata/stat-chain-shell.txt`, `internal/testkit/prockit/testdata/stat-chain-top.txt`, `internal/testkit/prockit/testdata/stat-service.txt`
  - Pattern departures: none
- `16-area-attach`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areacli/area_test.go`, `internal/areacli/attach.go`, `internal/areacli/exec_unix.go`, `internal/areacli/inside.go`, `internal/areacli/probe_linux_test.go`, `internal/areacli/start.go`, `internal/areacli/stop.go`, `internal/areaengine/area.go`, `internal/areaengine/attach.go`, `internal/areaengine/attach_linux.go`, `internal/areaengine/capmemory_linux.go`, `internal/areaengine/client.go`, `internal/areaengine/inside.go`, `internal/areaengine/kernel.go`, `internal/areaengine/protocol.go`, `internal/areaengine/supervisor.go`, `internal/areaengine/supervisor_linux.go`, `internal/reedcli/areaattach.go`, `internal/reedcli/cli.go`
  - Pattern departures: none
- `17-host-refusal`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/areahubrefusal_integration_test.go`, `cmd/lym/main.go`, `cmd/lym/main_test.go`, `internal/areacli/guard.go`, `internal/areacli/hub.go`, `internal/cliwire/doc.go`, `internal/cliwire/standalone.go`, `internal/cliwire/toldguard.go`, `internal/hubregistry/hubregistry.go`, `internal/lymcwd/lymcwd.go`, `internal/machinecli/cli.go`, `internal/machinecli/forget.go`, `internal/machinecli/hubs.go`, `internal/machinecli/set.go`, `internal/machinecli/start.go`, `internal/machinecli/start_test.go`, `internal/slackcli/wiring_geometry_test.go`
  - Pattern departures: none
- `18-spawn-site-refusals`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areacli/area_llm_test.go`, `internal/areacli/probe_linux_test.go`, `internal/hubgeom/areaboot.go`, `internal/shuttleengine/claudeengine/accountenv.go`, `internal/shuttleengine/claudeengine/accountenv_test.go`, `internal/shuttleengine/claudeengine/claudeengine.go`, `internal/shuttleengine/claudeengine/prepare_test.go`, `internal/shuttleengine/claudeengine/transcriptread.go`, `internal/shuttleengine/claudeengine/usersetup.go`, `internal/shuttleengine/claudeengine/usersetup_test.go`, `internal/shuttleengine/codexengine/codexengine.go`, `internal/shuttleengine/codexengine/config.go`, `internal/shuttleengine/codexengine/fixture_test.go`, `internal/shuttleengine/codexengine/home.go`, `internal/shuttleengine/codexengine/usage.go`
  - Pattern departures: none
- `21-area-github-token`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areacli/gitcredential.go`, `internal/githubclient/areatoken.go`, `internal/githubclient/token.go`
  - Pattern departures: none
- `22-area-slack-records`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configengine/config.go`, `internal/configengine/layers.go`, `internal/creelengine/dial.go`, `internal/envsource/envsource.go`, `internal/envsource/envsource_test.go`, `internal/hubgeom/hubgeom.go`, `internal/hubgeom/hubgeom_test.go`, `internal/hubgeom/pausegeom.go`, `internal/hubgeom/slackgeom.go`, `internal/lymcwd/anchor.go`, `internal/lymcwd/anchorread_test.go`, `internal/lymcwd/lymcwd.go`, `internal/lymdirs/dirs.go`, `internal/slackcli/areasetup.go`, `internal/slackcli/cli.go`, `internal/slackcli/wiring.go`, `internal/slackcli/wiring_config_test.go`, `internal/slackcli/wiring_test.go`, `internal/slackengine/beneath.go`, `internal/slackengine/forwarding.go`, `internal/slackengine/geometry.go`, `internal/slackengine/relay.go`, `internal/slackengine/watchdir_linux.go`
  - Pattern departures: none
- `23-area-slack-relay`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/areacli/inside.go`, `internal/areacli/relay.go`, `internal/areaengine/record.go`, `internal/areaengine/slackrelay.go`, `internal/areaengine/slackrelay_linux.go`, `internal/areaengine/supervisor.go`, `internal/creelcli/slackbridge.go`, `internal/orchcli/paths.go`, `internal/orchengine/state.go`, `internal/slackcli/area.go`, `internal/slackcli/cli.go`, `internal/slackcli/cli_test.go`, `internal/slackcli/wiring.go`, `internal/slackengine/arearelay.go`, `internal/slackengine/start.go`
  - Pattern departures: none
  - Signature changes: plan:internal/slackengine#productionStarter: productionStarter (edit target, was func productionStarter() starter) -> func productionStarter(primeName string) starter (The slack-relay start request carries the prime's name, and the relay seam takes only the action.); plan:internal/slackcli#slackCLI.runRelay: slackCLI.relay / runRelay (edit targets) -> runRelay func(ctx, hubPath, primeName string, areaSupervised bool) error; relay() takes areaSupervised (runRelay skips deps.Register only for the supervised relay.)
- `24-land-deploy-skip`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/battenshed/land.go`, `internal/battenshed/land_test.go`
  - Pattern departures: none
- `25-area-docs`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending lost, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/internal/beamcli (package)
    tmuxkit: process 4017271 left running by the package in /tmp/lym-1000/rr4sk/TestDobby_ReexecsOntoAReplacedBinary1192374967/001/container/warp-bare-LYMHUB/_bolt (deleted): ["/tmp/lym-1000/rr4sk/TestDobby_ReexecsOntoAReplacedBinary1192374967/002/lym" "loom" "pusher" "--worktree" "/tmp/lym-1000/rr4...
Full log: /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/.lym/verify/verify-18.log
Cards whose commits touched a failing package: 23-area-slack-relay
```

- Fixer 2 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/internal/areaengine.TestClient/OtherPeerIsRefusedBeforeAnythingIsSent (test)
    internal/areaengine/client_linux_test.go:102: ListenUnix() error = listen unix /srv/lf/9v2j/tmp/lym-999/rqn73/TestClientOtherPeerIsRefusedBeforeAnythingIsSent3699919917/001/supervisor.sock: bind: invalid argument; want nil
- github.com/Knatte18/loomyard/internal/proc.TestRunMemoryCapped/AChildWithinACapThatIsNoPageMultipleEndsOnItsOwn (test)
    internal/proc/memorycap_test.go:59: RunMemoryCapped(a child keeping 16 MB, 134217729) = killed false, exit status 2; want ended false
- github.com/Knatte18/loomyard/internal/proc.TestRunMemoryCapped/AChildWithinTheCapEndsOnItsOwn (test)
    internal/proc/memorycap_test.go:59: RunMemoryCapped(a child keeping 16 MB, 134217728) = killed false, exit status 2; want ended false
- github.com/Knatte18/loomyard/internal/testcover.TestRunAlone/MemoryCapped (test)
    internal/testcover/runner_test.go:209: RunAlone(TestStandInHoards) = {Name:TestStandInHoards Elapsed:0 Action:fail Profile:[] TimedOut:false MemoryCapped:false}; want {Name:TestStandInHoards Elapsed:0 Action:fail Profile:[] TimedOut:false MemoryCapped:true}
Full log: /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/.lym/verify/verify-20.log
Cards whose commits touched a failing package: 02-area-file, 04-area-restrict, 07-supervisor-protocol, 09-proc-area-scopes, 15-area-memory-caps, 16-area-attach, 23-area-slack-relay
```

- `4ab0f8a67e01d68c3cadb7d637898f88d1c473b8` fix: shorten the served area's socket path and take the farm memory-cap test settings
