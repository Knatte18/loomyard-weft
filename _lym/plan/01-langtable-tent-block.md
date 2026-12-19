# Card 1 — langtable-tent-block

**Create:**
- `plan:internal/langtable#Tent` -> `type Tent struct`
- `plan:internal/langtable#AgentCachePlaceholder` -> `const AgentCachePlaceholder = "{agent_cache}"`
- `plan:internal/langtable#tentFile` -> `type tentFile struct`
- `plan:internal/langtable#parseTent` -> `func parseTent(spelled tentFile) (Tent, error)`

**Edit:**
- `internal/langtable#Row`
- `internal/langtable#rowFile`
- `internal/langtable#parseRow`
- `internal/langtable/languages.yaml`
- `internal/langtable_test#TestShipped_SessionSettingsOfEachRow`
- `internal/langtable_test#TestParse_RefusesAMalformedTable`
- `internal/langtable/doc.go`
- `docs/languages.md`

**Uses:**
- `internal/langtable#parseSession`

**Intent:**
Each language row gains an optional tent block: the settings `internal/tenting` sets in every tented start of a hub of the row (D5).
A later card applies them, so this card only adds the data and its parse.
`Tent`, `tentFile`, `AgentCachePlaceholder` and `parseTent` go in a new file `internal/langtable/tent.go` with a file header,
since `langtable.go` is near the file-length cap.

- `Row` gains the field `Tent Tent`.
  `Tent` holds `Settings map[string]string`, each variable's name to its value, nil for a row with none.
  Its doc says a value may open with `AgentCachePlaceholder`, which lym fills with the hub's agent cache directory,
  or with `~/`, which names a path under the home directory of the start's user.
- `rowFile` gains `Tent tentFile` under the YAML key `tent`.
  `tentFile` holds `Settings []string` under `settings`, each a `NAME=value` entry, as `sessionFile` does.
- `parseTent` resolves the entries the way `parseSession` does: it refuses an entry that is not `NAME=value` and a name given twice.
  It also refuses a value that holds a `{...}` placeholder other than `AgentCachePlaceholder`.
  It refuses `AgentCachePlaceholder` anywhere but at the value's start, followed by its end or a `/`.
  It refuses a value with a `..` path component, so every `{agent_cache}` value lies beneath the cache.
  Each refusal names the entry and what a valid one looks like, as the session refusals do.
  `parseRow` calls it beside `parseSession` and sets `Row.Tent`.
  `AgentCachePlaceholder` is the one spelling of the placeholder, which `internal/tenting` reads.
- `internal/langtable/languages.yaml` gets a `tent:` block with `settings:` on the five rows D5 names.
  The `none` row gets none, since its hubs run no build or package tool.
  Each row's comment says what the block is for: these variables apply in tented starts alone, and their values win over session settings of the same name.
  - `go`: `GOCACHE={agent_cache}/go-build`, `GOMODCACHE={agent_cache}/go-mod`, `GOTOOLCHAIN=local`.
  - `dotnet`: `NUGET_PACKAGES={agent_cache}/nuget-packages`, `NUGET_HTTP_CACHE_PATH={agent_cache}/nuget-http`,
    `NUGET_PLUGINS_CACHE_PATH={agent_cache}/nuget-plugins`, `DOTNET_CLI_HOME={agent_cache}/dotnet-home`,
    and `NUGET_FALLBACK_PACKAGES=~/.nuget/packages`.
    It also gets the farm block's literal entries, in the farm block's order:
    `DOTNET_CLI_TELEMETRY_OPTOUT=1`, `DOTNET_NOLOGO=1`, `DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1`, `DOTNET_GENERATE_ASPNET_CERTIFICATE=false`,
    `DOTNET_ADD_GLOBAL_TOOLS_TO_PATH=false`, `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true`, `DOTNET_MULTILEVEL_LOOKUP=0` and `MSBUILDDISABLENODEREUSE=1`.
    It takes none of the farm's `{home}` or `{temp}` entries.
  - `python`: `UV_CACHE_DIR={agent_cache}/uv`.
  - `typescript`: `npm_config_cache={agent_cache}/npm`. The row's `session` block stays as it is.
  - `rust`: `CARGO_HOME={agent_cache}/cargo`.
- `docs/languages.md` gains a `## The tent group` section after the session group.
  It says what `tent.settings` are, where `{agent_cache}` and a leading `~/` point,
  that a `~/` value is set only when its path exists at the start, and that a tent setting wins over a session setting of the same name in a tented start alone.
  Its opening list of a row's groups gains an optional `tent` group after the `session` group,
  and the session group's section says a tent setting of the same name takes its place inside a tented start.
- `internal/langtable/doc.go`'s list of what a row holds gains the tent settings a tented start of the hub sets.

Tests, all tier0:
- `TestShipped_SessionSettingsOfEachRow` gains a `wantTent` column, which pins each shipped row's `Row.Tent.Settings` from the literals above, nil for `none`.
  Its doc comment names the tent settings too.
- `TestParse_RefusesAMalformedTable` gains rows that set `tent: {settings: [...]}` on `validRow`:
  `ATentSettingWithAnUnknownPlaceholder` (`A={home}/x`),
  `ATentSettingWithTheCachePlaceholderInside` (`A=/x{agent_cache}`) and `ATentSettingLeavingTheCache` (`A={agent_cache}/../x`).
  Each asserts the refusal's text, as the session rows do.
  These tests add under 0.1 seconds to one `tier0` run.

**ImpactSummary:** `Row` gains one field that only later cards read; the table parse refuses five new malformed shapes; no existing row or consumer changes.
