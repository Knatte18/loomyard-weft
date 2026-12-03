# Card 6 — area-env

**Create:**
- `plan:internal/reedengine#StripSpawnIdentity` -> `func StripSpawnIdentity(env []string) []string`
- `plan:internal/areaengine#AreaDirEnv` -> `const AreaDirEnv = "LYM_AREA_DIR"`
- `plan:internal/areaengine#EngineConfigDir` -> `func EngineConfigDir(name string) (dir string, inside bool, err error)`
- `plan:internal/areaengine#EnvRoots` -> `type EnvRoots struct`
- `plan:internal/areaengine#Env` -> `func Env(host []string, roots EnvRoots) []string`
- `plan:internal/areaengine#ClientEnv` -> `func ClientEnv(host []string) []string`
- `plan:internal/areaengine_test#TestEnv` -> `func TestEnv(t *testing.T)`

**Edit:**
- `internal/reedengine#stripTraceID`
- `internal/reedengine#stripIdentityEnv`
- `internal/reedengine#Engine.ensureServerAndSessionLocked`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `internal/areaengine/doc.go`

**Uses:**
- `internal/reedengine#TestStripIdentityEnv_DropsNameParentAndRunMarkOnly`

**Intent:** The area's environment of D3 and the attach client's of D6, both from allow lists, never from the host shell's environment.

reedengine: move `stripTraceID` and `stripIdentityEnv` unchanged out of `lifecycle.go` into a new file `spawnenv.go`, and add `StripSpawnIdentity`, which applies both in that order.
`Engine.ensureServerAndSessionLocked` calls `StripSpawnIdentity` in place of the two calls, a behaviour-preserving change that `TestStripIdentityEnv_DropsNameParentAndRunMarkOnly` keeps covering.
`lifecycle.go` shrinks by the moved lines; `cmd/lym#fileLengthRatchet`'s `internal/reedengine/lifecycle.go` entry is lowered to the file's new count (`PATTERN-file-length`).

`EnvRoots` carries what the supervisor sets: the run directory it holds under the area root, the area root, the area's Go build and module caches, the hub's area directory (`HubAreaDir`), the git host to set a credential helper for (`github.com`), and the lym binary path the helper names.
`Env` keeps from `host` only `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `COLORTERM`, `LANG`, `LC_*`, `TZ` and `LYM_*`;
drops `LYM_LOG_FILE`, as the watchdog spawn does, and passes the rest through `reedengine.StripSpawnIdentity`;
then sets `TMPDIR` and `GOTMPDIR` to the run directory, `TMUX_TMPDIR` to the area root, `GOCACHE` and `GOMODCACHE` to the area's caches (D6), and `LYM_AREA_DIR` (`AreaDirEnv`) to the hub's area directory, overriding any host value;
then appends D11's `GIT_CONFIG_COUNT=2`, `GIT_CONFIG_KEY_0=credential.https://github.com.helper` with an empty `GIT_CONFIG_VALUE_0`, which resets the helper list (gitcredentials(7)), and `GIT_CONFIG_KEY_1` the same key with value `!<lym binary> area git-credential`.
So no bus variable, token or credential the operator exports reaches the launcher, the server or any pane (D3's bound); a variable a pane needs beyond the list goes in the env module's `env.vars`.
`ClientEnv` keeps only `TERM`, `COLORTERM`, `LANG`, `LC_*` and `TZ` (D6).
Every allowed name and prefix is one named constant.

`EngineConfigDir` answers where an engine's config directory lives inside an area (D10): when `HostProc().Self()` finds the process inside an area, `<$LYM_AREA_DIR>/<name>`, refused when the variable is unset or not an absolute clean path, naming the way forward: start the session from a pane of the area; outside an area, `inside` false.
Whether the process is inside comes from the inside test alone (D3); the variable only places the directory, which an agent could only move within its own grants.
The env module cannot set a `LYM_*` variable (`internal/envconfig/config.go`), so no hub layer moves it.

`TestEnv`, tier0, under 0.1 seconds added to one `tier0` run, from D3's and D6's criteria: a host environment holding `GH_TOKEN`, `GITHUB_TOKEN`, `DBUS_SESSION_BUS_ADDRESS`, `XDG_RUNTIME_DIR`, `SSH_AUTH_SOCK`, `ANTHROPIC_API_KEY`, `LYM_LOG_FILE`, `LYM_TRACE_ID` and `LYM_STRAND_NAME` beside `PATH`, `HOME`, `LC_ALL` and `LYM_LOG_LEVEL` gives `Env` exactly the kept four, the six set variables and the three `GIT_CONFIG_*` entries with their literal values;
`ClientEnv` of the same host gives `LC_ALL` alone with `TERM` when present.
The tier2 flow test (card 13) checks the same through `/proc/<pid>/environ` of real area processes.

**ImpactSummary:** Moves two unexported reedengine helpers to a new file behind one exported wrapper with one internal caller; adds pure areaengine members; lowers one ratchet entry.
