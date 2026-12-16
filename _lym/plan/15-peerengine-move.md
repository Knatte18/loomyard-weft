# Card 15 — peerengine-move

**Rename:**
- `internal/peerengine/claim.go` -> `lymnet/peerengine/claim.go`
- `internal/peerengine/claim_test.go` -> `lymnet/peerengine/claim_test.go`
- `internal/peerengine/dirs.go` -> `lymnet/peerengine/dirs.go`
- `internal/peerengine/doc.go` -> `lymnet/peerengine/doc.go`
- `internal/peerengine/linkline.go` -> `lymnet/peerengine/linkline.go`
- `internal/peerengine/offer.go` -> `lymnet/peerengine/offer.go`
- `internal/peerengine/peerengine_test.go` -> `lymnet/peerengine/peerengine_test.go`
- `internal/peerengine/policy.go` -> `lymnet/peerengine/policy.go`
- `internal/peerengine/record.go` -> `lymnet/peerengine/record.go`
- `internal/peerengine/setup.go` -> `lymnet/peerengine/setup.go`
- `internal/peerengine/setup_integration_test.go` -> `lymnet/peerengine/setup_integration_test.go`
- `internal/peerengine/ssh.go` -> `lymnet/peerengine/ssh.go`
- `internal/peerengine/sshwords.go` -> `lymnet/peerengine/sshwords.go`
- `internal/peerengine/testmain_test.go` -> `lymnet/peerengine/testmain_test.go`

**Create:**
- `plan:lymnet/peerengine#shellQuote` -> `func shellQuote(s string) string`

**Edit:**
- `lymnet/go.mod`
- `lymnet/go.sum`
- `internal/farmserve#`
- `internal/gatecli#`
- `internal/machinecli#`
- `internal/peercli#`
- `internal/testkit/farmkit#`
- `internal/viewcli/farm.go`
- `cmd/lym/farm.go`
- `cmd/lym/farmownuser.go`
- `cmd/lym/farmwatch.go`
- `cmd/lym#spawnObservabilityAllowedSpawners`
- `plan:internal/netstate#PeerDirs`
- `docs/overview.md`
- `pattern/PATTERN-cli-cobra.md`

**Uses:**
- `internal/viewcli/doc.go`

**After:**
- `5-module-records`
- `6-module-spawn`
- `10-module-names`
- `13-farmcore-move`
- `14-lymrelease-move`

**Intent:** Move the peer record, offers, policy and setup script into the module with `git mv`, onto the module's own owners.

In `lymnet/peerengine`:

- `lymdirs`, `lock` and `state` uses become `netdirs`, `filelock` and `records`, with the same paths.
- `replaceFile` goes: the policy file and the setup script are written with `records.WriteFile` and their own modes, 0644 and 0600.
  Keys and the operator's authorized keys file are written with it at 0600, the mode they get now.
- `shell.Posix().Quote` becomes `shellQuote`, which wraps its argument in single quotes and escapes each quote in it.
  It quotes words of the root script and the relay key line, never a pane's command line.
- `SSHCommand` builds its command with `spawn.Command`, keeping its signature; its callers still start it and log it.
  Its entry leaves `spawnObservabilityAllowedSpawners`.

No API changes.
`lymnet/go.mod` requires `golang.org/x/crypto` and `github.com/google/go-cmp` at lym's versions,
and the same `go get` names every indirect module they bring, `golang.org/x/sys` among them, at lym's version.

The tests use `tiercheck`, `testmain`, `netdirs` and `netkit`.
`TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts` stays `tier1`,
and its lym path gains a single quote, so the script root runs is checked to hold `'/opt/operator'\''s/lym'` and to pass `sh -n`.
That quoting is critical, since a break of it would run an unintended word as root.

In the listed lym files only import lines change;
`grep -rn 'internal/peerengine' --include=*.go --include=*.md .` finds every place, and afterwards only `docs/research`.
`docs/overview.md`'s tree lines for the package and for `internal/peercli`, and the `peercli` line of `pattern/PATTERN-cli-cobra.md`, take the new path.

The existing tests cover the rest and add no time to a `tier0` run.

**ImpactSummary:** Import lines in seven lym packages; the record, policy, script and key files keep their paths, content and modes.
