# Card 4 — tent-settings

**Create:**
- `plan:internal/tenting#tentSettings` -> `func tentSettings(boltDir, cache, home string) (map[string]string, []string, error)`

**Edit:**
- `internal/tenting#Confinement`
- `internal/tenting#Confinement.LineWithEnv`
- `internal/tenting#forAgent`
- `internal/tenting#CreateAgentCache`
- `internal/tenting_test#TestForAgent`
- `internal/tenting_test#TestConfinement_Line`
- `internal/tenting_test#TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount`
- `internal/shuttleengine#TestCodeRunConfinement`
- `internal/tenting#ForAgent`
- `internal/shuttleengine/doc.go`
- `docs/typescript-hub.md`
- `docs/overview.md`

**Uses:**
- `internal/langtable#AgentCachePlaceholder`
- `internal/tenting#AgentCacheDir`
- `internal/tenting#ensureBeneath`
- `internal/tenting_test#confineTaskStart`
- `internal/shuttleengine#Runner.createGoCachesAhead`
- `internal/shuttleengine#boltDeclaringRecords`

**After:**
- `1-langtable-tent-block`
- `2-agent-cache-policy`
- `3-operator-refusals`

**Intent:**
Apply the hub's language row's tent settings inside every tented start `internal/tenting` builds (D2, D5): a session's, a host-started code run's and a nested code run's.
No untented process gets them, since only `forAgent` puts them in an environment.
`tentSettings` goes in `internal/tenting/agentcache.go`.

- `tentSettings(boltDir, cache, home)` loads the hub's gate config through `gateslot.LoadConfig(configengine.Dirs{Board: boltDir})`.
  The gate config is a hub-wide module (`HubWide: true` on its `internal/configreg` entry), so no worktree layer sets `gate.scoper`,
  and the Bolt checkout's layers name the same row `hubgeom.sessionEnv` reads through `fabricengine.ConfigDirs`.
  It reads `Language().Tent.Settings` from what the load returns, never a package table (`PATTERN-language-table`).
  A hub whose gate config is absent, `gateslot.ErrConfigAbsent`, has no settings.
  A load that fails otherwise fails the start, wrapping the load error with `%w` and naming the gate config.
  Its way forward is the load error's own when that names one, and otherwise "fix the gate config file the error names from a host shell, then start again", as `TentingUnreadable` words it.
  It fails rather than warns, unlike `hubgeom.sessionEnv`, which warns and adds no setting, since a start without its cache variables would send every tool's cache into the private home.
  For each setting, in name order, the value is resolved:
  - A value opening with `langtable.AgentCachePlaceholder` takes `cache` in its place.
    `ensureBeneath(lymdirs.AgentCacheRoot(home), value)` then checks and creates it, so the start's resolution refuses a link before it creates anything beneath it (D4).
    The parse's refusals of `..` and of a misplaced placeholder keep every `{agent_cache}` value beneath the cache.
    `tentSettings` and `forAgent` return its refusal wrapped with `%w`, so it still matches `tenting.ErrNeedsOperator` and card 3's mark halts the run.
    Its input is a session that replaced a setting's directory, such as `{agent_cache}/go-build`, with a link inside the cache its grant writes.
  - A value opening with `~/` takes `home` in its place.
    It is a host path, set only when `os.Stat` finds it at this start.
    So the C# row's `NUGET_FALLBACK_PACKAGES` is left out on a machine with no `~/.nuget/packages` (D5).
  - Any other value is set as written, as `GOTOOLCHAIN=local` is; none is created (D4).
  It answers the variables and their names.
- `Confinement` gains the field `TentNames []string`, the names of the variables `Env` holds for the row's tent settings.
  `forAgent` calls `tentSettings` only when the policy declares `agent_cache`, after it fills that placeholder.
  It copies the variables into `confinement.Env` and their names into `TentNames`.
  So every setting reaches the program through `Confinement.Env` with no `env.keep` entry.
  A nested start's lym resolves its own confinement through the same call and sets them again (D2, D5).
- `Confinement.LineWithEnv` leaves out an entry of `env` whose name `TentNames` holds.
  The line writes `env`'s `NAME="$NAME"` words after `Env`'s, so an entry left in would win.
  This covers the row's session settings that `hubgeom.EnvEntries` hands a tented rename check, and a gate tier's own entries that `gaterun.NewShellChild` passes, since both reach that one function.
  Its doc says so; no other name of `env` is dropped.
  Bound: only a name a tent setting sets is dropped, and only in a tented start, so an untented line and every other caller entry are unchanged.
- `CreateAgentCache` also creates each `{agent_cache}` value of the row's tent settings, through `tentSettings`, so Codex's Prepare and the tools find them before the start.
  It still returns `ensureBeneath`'s error, which `Runner.createGoCachesAhead` logs and skips on.
- `docs/overview.md`'s tenting paragraph gains the tent settings.
  It says a tented start sets the row's tent block beneath the hub's agent cache, and a host path only where it exists.
  It also says a nested start's tools write their temporary files beneath the `TMPDIR` tenter names and their caches beneath the agent cache.
- `ForAgent`'s doc comment, which says `Env` holds the shell level, says it also holds the row's tent settings.
- `internal/shuttleengine/doc.go`'s sentences on the variables the program inside tenter gets name the tent settings among them.
- `docs/typescript-hub.md`'s passage on the sessions' npm cache says a tented session's cache lies beneath the hub's agent cache,
  and that an `npm_config_cache` in `env.vars` does not move it there.

Tests:
- `TestForAgent` (tier0) gains a `gate` column that, when set, writes the hub's gate config under the row's Bolt checkout, as `gate.scoper: <row>`.
  The row creates `<bolt>/_lym` and then calls
  `configengine.Set(configengine.Dirs{Board: bolt}, gateslot.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: gateslot.ScoperKey, Value: tt.gate}})`.
  It also gains `wantEnv map[string]string`, which the row compares with the confinement's `Env` less `SHLVL`.
  - `SetsTheRowsTentSettingsBeneathTheAgentCache`: `gate` `dotnet` with no `~/.nuget/packages` under the home.
    It wants each `{agent_cache}` setting of the shipped `dotnet` row filled with the agent cache stand and each literal entry.
    It wants no `NUGET_FALLBACK_PACKAGES`, and `TentNames` holding exactly `wantEnv`'s names.
    `wantHomeDirs` gains each created setting directory.
  - `SetsAHostPathSettingThatExists`: the same with `<home>/.nuget/packages` created first, which wants `NUGET_FALLBACK_PACKAGES` set to it.
  - `ATentSettingBeneathALinkIsRefused`: `gate` `go`, with card 2's `setup` column creating `<home>/.cache/lym-agent/<hash>` and making `go-build` in it a link to a fresh directory.
    It wants an error matching `tenting.ErrNeedsOperator` that names the link and `host shell`, and nothing created at the link's target.
    It guards the planting path D4's Bound names, a link a session leaves in its hub's cache.
- `TestConfinement_Line` (tier0) gains `DropsAnEntryATentSettingSets`.
  Its confinement is `Tenter: /opt/bin/lym`, `Env: {GOCACHE: /c}`, `TentNames: [GOCACHE]`, and its env is `[GOCACHE=/host, A=1]`.
  It wants `'/opt/bin/lym' tenter run -- 'env' 'GOCACHE=/c' A="$A" 'sh' -c 'go test ./x'`.
- `TestCodeRunConfinement` (tier0): `SwitchOnRunsUnderTheHubsOnePolicy`'s Bolt checkout gains a gate config naming `go`,
  written by the same `configengine.Set` call with the value `go`, after `<bolt>/_lym` is created.
  Its env want gains `GOCACHE` and `GOMODCACHE` beneath the agent cache, through `agentCacheOf` of the row's seams home, and `GOTOOLCHAIN=local`.
  This is the host-started tented code run (D5).
- `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` (tier1) sets `gate.scoper` to `go` in the copied hub's default layer through `configengine.Set` before `confineTaskStart`, as `TestOperatorLaunchInTenter` sets the tenting switch.
  Its nested start then runs `case "$TMPDIR" in /tmp/?*) ;; *) exit 1;; esac && echo probe >"$GOCACHE/probe"` through the nested line.
  It asserts the line runs, so the nested code's `TMPDIR` is tenter's directory beneath `/tmp`.
  It also asserts that `go-build/probe` exists on the host beneath the hub's agent cache under the test's home (D2).
  Every check the test makes today still holds.

The tier0 rows add about 0.3 seconds to one `tier0` run.

**ImpactSummary:** `forAgent` now reads the hub's gate config and sets the row's tent variables in every tented start; `LineWithEnv` drops a caller entry only for a tent-set name; `CreateAgentCache` creates the setting directories too; no signature changes.
