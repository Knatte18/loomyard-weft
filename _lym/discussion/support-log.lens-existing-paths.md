```yaml
lens: existing-paths
outcome: reported
```

I checked the paths an existing lym run takes through each decision's state.

**Paths traced, per decision**

- **D4: required `machine` block, enforced by `langtable.Parse`.** The shipped load (`//go:embed languages.yaml`) survives once every shipped row carries the block. Hand-written test tables that call `langtable.Parse` break: `internal/planparser/planlanguage_test.go`, `internal/gatecli/scopekind_test.go`, `internal/gatecli/farmroute_test.go`, `internal/farmlisten/provision_test.go`, `state_test.go` and `node_launch_linux_test.go`. Others likely break too, such as `internal/testkit/farmkit/farmkit.go` if it builds YAML rows.
- **D4, farm server (`internal/farmserve/language.go`).** It parses its own build's table, so it survives. A farm running an older lym binary parses its own embedded file, which never meets the new key.
- **D4, consumers that read every row** (`internal/shellguard/sourcefiles.go`, landing fixer cap, `internal/gateslot/reinterpret.go`). They survive because they ignore the new field.
- **D5: `hubregistry.Live`.** It reads the machine record through `internal/state` and the shortname file through `fabricengine.ReadShortname`, which runs no git, so it survives on a machine whose git is missing or below the floor. Good: the git item can still be reported.
- **D5: loading each hub's gate config.** `gateslot.LoadConfig(configengine.Dirs)` has only hub-scoped, non-test callers today: `beamcli`, `hubgeom`, `configreg` and the engines. No machine-wide verb loads another hub's gate config. `lym machine start` shells out to `lym beam start` in each hub's prime. So the record's "the way other machine-wide verbs load it" points at no precedent.
- **D5, `shuttle.tenting` per hub.** The same is true here: no machine-wide reader exists.
- **D6: GitHub token.** `internal/githubclient` exports no token resolver: `resolveToken` is unexported, and `realRunGHAuthToken` runs `gh auth token`. The check needs a new exported function inside `githubclient`. That fits `PATTERN-github-auth`, but the record is silent on it. A successful resolve also writes the on-disk token cache (`writeCachedToken`). That is harmless, but it means the check is not a pure read.
- **D6: git and tmux floors.** `gitexec` caches its floor check per process. The verb's own re-check after an apt upgrade probes the version line again, so it survives.
- **D3 / D1: re-check after install.** The re-check after a user-level installer runs a `PATH` lookup inside the same process. rustup puts its programs in `~/.cargo/bin` and uv in `~/.local/bin`, and they reach `PATH` only through a new login or shell rc. The verb's own `PATH` stays stale. This breaks D1's exit code (next section).

**Findings**

1. **MEDIUM, design, D4.** A required `machine` block breaks every test that hands `langtable.Parse` a hand-written table: the planparser, gatecli and farmlisten tests, and possibly farmkit. The record says only that the parser refuses a row without the block. It doesn't say that test fixtures and kit-built tables must gain the block. The other option is to make the block required only on the shipped table, checked by a tier0 test over the embedded file, so `Parse` keeps accepting a row without it. Evidence: the `langtable.Parse(` callers listed above, and `Parse` decoding with `KnownFields(true)` and refusing per-row rules.
2. **MEDIUM, design, D3 and D1.** After rustup or uv installs successfully, the same process re-checks with a stale `PATH`. The program counts as missing, and the verb exits non-zero after a correct install. D3's last sentence treats "placed outside `PATH`" as a reported failure. A rustup install always lands there until a new shell starts, so a successful install reads as a failure. The fix: re-check a row-installed program against the installer's known bin directory, or the current process's `PATH` plus that directory, and report "installed, open a new shell" as success.
3. **LOW, consistency, D5.** "Loads each hub's gate config the way other machine-wide verbs load it" cites a precedent that does not exist. Every non-test `gateslot.LoadConfig` caller is hub-scoped, and `lym machine start` goes through a `lym beam start` subprocess. The decision should say the verb builds `configengine.Dirs` from each hub's prime path, per `PATTERN-cwd-resolution`, which gives engines absolute paths and keeps `lymcwd` out. The same goes for the `shuttle.tenting` read.
4. **LOW, design, D6.** The token check needs a new exported reader in `internal/githubclient`. The record doesn't say so, nor that a resolve writes the token cache and may spend up to 5 seconds on `gh auth token`.

**Calls beyond my context**

1. `grep` for `langtable.Parse`/`Load` callers and inline farm rows in tests, to find who parses tables besides the shipped load.
2. `grep` for `langtable.Parse(` callers, the gate config `Languages` field and `Parse`'s doc, to see which callers hand-write tables and what `Parse` refuses.
3. `grep` for `hubregistry` `Live`, the `PATTERN-github-auth` text and the config loaders, to check whether `Live` runs git and where the token rule sits.
4. `grep` for `fabricengine.ReadShortname` and the `githubclient` exports, to confirm `Live` reads a file without git and that no exported token reader exists.
5. `grep` for the `gateslot` and `configengine` load functions and their non-test callers, to check whether any machine-wide verb loads a hub's gate config.
