```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, output, key, message and file shape, I traced what reads or describes it, and checked that set against the repository's rules.

**Per change: what reads it, and whether the diff covers it**

- **`lymfarm commands` argv, now two arguments, and the runner's `-go-dir` flag**
  - Readers: `cmd/lymfarm/main.go` (dispatch, `exitUnknown`, package doc), `farmserve/namespace_linux.go:188` (the one spawn of the commands mode), `ParseRunnerArgs`, `launch.modeArgs`.
  - No other site starts `commands`. Covered.
- **`prepareInstallDirs` and `newDialer` signatures**
  - Readers: `serve.go:177` and `serve.go:274`; `rootprep_linux_test.go:84`. Covered.
- **`ProtocolVersion` going from 2 to 3**
  - Readers: `relay_test`, `socket_test`, `state_test` and the `newRelay` and `DownReason` messages.
  - No other "protocol 2" literal remains in Go or markdown. Covered.
- **`Hello` gains slice fields**
  - Readers: `serve_test` TestRun now compares with `reflect.DeepEqual`; the `pairing_test` field-name table is updated.
  - The `farmwire/doc.go` frozen-message paragraph carries the append-only exemption. Covered.
- **New frames 13–16, `Provision`, `ProvisionState` and `RunRequest.go_version`**
  - Readers: `pairing_test` (frame values, JSON names, `//lym:seam` lines), `farmwire/doc.go` Provisioning section, both `control` switches. Covered.
- **`spool.receive` now ends on `FrameGoEnd`**
  - Readers: the run-tree spool users. Unaffected, since the end case only widens. Covered.
- **`unpackTar` split into `unpackStream` and `unpackFiles`**
  - Readers: the existing `unpackTar` callers, whose behaviour is unchanged. Covered.
- **New key `gate.farm.packages`**
  - Covered: `keynames.go`, the `ConfigSpec` guard category, the `ConfigSpec` doc comment, `template.yaml`, `config_test` `templateDefaults`, `gatecli/farm_test` template rows, `docs/overview.md`.
  - **Not covered:** the `gateslot` package doc's `# Config` section (`internal/gateslot/doc.go:106-109`). It describes each farm key and never names this one.
- **`farmlisten.Farm` gains `provisioned` and `down`; `DownReason` gains a provisioning case**
  - Covered: `state_test` AFailedInstall row, `newRelay`, `farmlisten/doc.go`.
  - **Not covered:** `internal/gatecli/doc.go:420`, the `lym gate status` contract, still lists every not-up reason without this new one.
- **Listener behaviour: `go env` at start, a Provision on hold, the run request stamped with the Go version**
  - Covered: `docs/overview.md`, `farmlisten/doc.go`.
  - **Not covered:** `internal/gatecli/doc.go:392-411` documents what `lym gate farm listen` does at length and leaves out both the `go env` read and provisioning. This is the same file as the status-reason gap, so I filed both as one finding.
- **Runner refusal text: "no go on PATH" becomes "Go version lacking"**
  - Readers: `farmserve/doc.go` (updated), the `runner.go` doc comment (updated). Covered.
- **`gitexec.VersionLine` (new export)**
  - Reached from `cmd/lymfarm` through `farmserve.readGitLine`, so PATTERN-test-only-code holds. PATTERN-gitrepo-client-boundary holds, since git runs through `gitexec`.
- **`lymdirs.FarmGoIncomingPattern`**
  - Readers: `farmserve.openGoStream` and the integration test's glob, which uses a literal. PATTERN-lym-files holds.
- **Repository rules**
  - PATTERN-lym-files link rule: the new `os.Symlink` calls are in test files only, and the scan does not cover test files (`pattern/PATTERN-lym-files.md`, Filesystem links, "Bound: test files are not scanned"). No finding.
  - PATTERN-daemon-wakeups: the update retry has its own deadline of `AptLockBound`, so it is not an unbounded wait, and the lease waiter blocks on a channel. No finding.
  - PATTERN-child-processes: `go env`, `tmux -V`, `apt-get` and `git --version` are each logged when spawned and waited on. No finding.
- **Commit messages and trailers**
  - No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers are in the range, and none is needed.
  - The edits to tests that existed at the base tighten or carry forward their assertions (protocol 3 strings, `DeepEqual`); none loosens a check.
  - Declared PATTERN changes: the directive declares none.

**Findings**

1. **LOW · consistency** · `internal/gateslot/doc.go:106`
   The gate package doc's `# Config` section describes `gate.farm.enabled` and `gate.farm.listen` but not the new guard key `gate.farm.packages`: its default, what the farm does with it, and that only the hub file sets it.
   Evidence: `internal/gateslot/doc.go:100-109`, against `keynames.go:23`, `config.go:170` and `template.yaml`.
2. **LOW · consistency** · `internal/gatecli/doc.go:420`
   The `lym gate status` contract lists every reason a farm is not up as "no live listener, no connected farm or a farm of another protocol version". `DownReason` now also returns the "takes no run of this hub: <cause>" reason for a farm that failed to provision.
   The `lym gate farm listen` paragraph (`doc.go:392-411`) also leaves out that the listener reads `go env GOVERSION GOROOT` at start and provisions each held farm with its Go and `gate.farm.packages`.
   Evidence: `internal/gatecli/doc.go:392-420`; `internal/farmlisten/state.go:116-117` (diff 003, lines 616-617); `internal/gatecli/farm.go:148-155`.

Tool calls:
1. `git grep` for callers of `CommandsMode`, `prepareInstallDirs`, `newDialer`, protocol literals and the farm key names, plus the fslink section of PATTERN-lym-files. The context held the definitions but not the repo-wide callers or the link rule's bounds.
2. `gateslot/doc.go` Config section, and a grep for stale mentions of the changed behaviour. The context lacked the package docs outside the diff.
3. `farmwire/doc.go` frozen section, the farm docs and the PATTERN-daemon-wakeups list. The context lacked the unchanged frozen paragraph and the declared loop list.
4. PATTERN-daemon-wakeups "What counts" and rule text. Needed to decide whether the bounded update retry falls under the rule.
5. `gatecli/doc.go` listen and status sections. Needed for the status reason list that `DownReason` feeds.
