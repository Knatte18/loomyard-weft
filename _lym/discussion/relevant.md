# Relevant files

- `internal/sandboxhub/sandboxhub.go` `Permits`, `RunMayWrite` — today's sandbox permit, which the admission table joins
- `internal/configcli/hubwide.go` `hubWriteRefusal` — the default-layer write guard and its `creel` refusal the child still runs
- `internal/configcli/configcli.go` `realHubWriteGuard` — wires the guard into every default-layer and machine-layer write
- `internal/boardcli/runsettings.go` `refuseRunSettingsCaller`, `sessionOf` — refuses a task session's run_settings change; feeds the sandbox permit to the board
- `internal/configengine/layers.go` `CategoryExecutable`, `CategorySourcedFile`, `CategoryConfinement` — the key categories D4 refuses
- `internal/shuttleengine/config.go` — classifies `shuttle.tenting` as Confinement and reads the switch
- `internal/shuttleengine/tenter.go` — the tenting state n/a, where code runs unconfined whatever the switch says
- `internal/strandbroker/decide.go` `Decide` — the broker's closed request dispatch the `sandbox` request joins
- `internal/strandbroker/handlereffects.go` — how the host spawns the lym binary for a broker start and builds its environment
- `internal/lymcwd/lymcwd.go` `NamedWorktree` — resolves a hub's named worktree on the host, without checking it exists
- `internal/selfexec/binary.go` `LymBinary` — names the lym binary the host runs
- `internal/tenting/agentpolicy/grants.yaml` — the shipped agent policy and its header list of what a session can reach
- `internal/creelcli/smoke_broker_test.go` `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` — tier 2 smoke test the sandbox case joins
- `pattern/PATTERN-strand-broker.md` — the background the PATTERN change rewrites
