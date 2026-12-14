# Relevant files

- `internal/farmlisten/update.go` — sends the farm this machine's lymfarm on a build mismatch, the swap this task stops
- `internal/farmlisten/doc.go` — the listener's connection, SSH forward, provisioning and update behaviour
- `internal/farmserve/serve.go` `BuildID` — the build id is the lymfarm file's SHA-256
- `internal/farmserve/update.go` — the farm's side of an update: hash check, probe, swap, refused builds
- `internal/selfexec/binary.go` `LymBinary`, `FarmBinary` — where the running lym and its lymfarm live, the install targets
- `internal/hubgeom/hubdaemontent.go` `RefuseHubDaemonInTent` — the refusal a verb gives inside a tent
- `internal/lymdirs/dirs.go` `CredentialDirName` — names state dirs; the release dir, pin file and lock join it
- `internal/gatecli/farmdoc.go` — pairing, start and listener start verbs the release rides on; a replaced binary drains the listener
- `internal/gatecli/pair.go` `startScriptRun` — the farm's start script, the second path that swaps the farm's server
- `internal/gatecli/farmssh.go` — the background start a gate call runs while no farm is connected
- `internal/machinecli/cli.go` — the machine subtree the release verbs join
- `internal/testkit/lymbin/farm_linux.go` `StartFarm` — starts a real farm server in tests
- `tools/deploy/main.go` `installBinary`, `syncPlugins`, `mirrorFiles`, `programs` — builds, installs and mirrors the plugin
- `pattern/PATTERN-gate-farm.md` — what travels to a farm and how the farm is confined
