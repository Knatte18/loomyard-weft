# Card 20 — codex-area-home

**Create:**
- `plan:internal/areacli_test#TestAreaEngineSessions` -> `func TestAreaEngineSessions(t *testing.T)`

**Edit:**
- `internal/shuttleengine/codexengine#Codex`
- `internal/shuttleengine/codexengine#NewFromConfig`
- `internal/shuttleengine/codexengine#Codex.readyHome`
- `internal/shuttleengine/codexengine#Codex.prepareHome`
- `internal/shuttleengine/codexengine#TestPrepare_ReadiesHome`
- `internal/shuttleengine/codexengine/doc.go`

**Uses:**
- `internal/areaengine#EngineConfigDir`

**Intent:** D10 for Codex: inside an area `CODEX_HOME` is the area's own directory, `codex.yaml`'s `home` is ignored, and no link reaches the operator's Codex home.

`Codex` gains a seam field `areaDir func(name string) (string, bool, error)`; `NewFromConfig` sets it to `areaengine.EngineConfigDir`, and nil, as the tests' hand-built receivers leave it, reads as outside an area.
Inside an area `readyHome` takes `<area dir>/codex` as the lym home and passes it to the launch line's `CODEX_HOME` as it does any home, ignoring `resolveHomes`' `home` and operator home;
`prepareHome` makes no link to the operator's `auth.json` or `sessions`, so Codex keeps both in the area's own directory, and renders its `config.toml` trust there as today.
Outside an area nothing changes.
The package doc, which says the lym home links the operator's `auth.json` and `sessions`, is edited to say that inside an area it links nothing.

`TestPrepare_ReadiesHome`, tier0, gains a row under 0.1 seconds added to one `tier0` run: with the seam answering inside at a temp `codex` directory, the home holds no link to the operator home's `auth.json` or `sessions`, and the launch line leads with `CODEX_HOME` set to that directory.

`TestAreaEngineSessions`, tier3 (a real LLM session, run by hand), skipping below Landlock ABI 9, in an area started over a `hubforge` hub:
an agent session under a listed account and under the default one writes its transcript under `<hub>/.lym/area/`, `TranscriptReader` reads it there, and a write to the host's `~/.claude` from the pane fails;
Claude Code installs a plugin from a local-directory marketplace into the area's config directory;
a Codex session writes its `auth.json` and sessions under `<hub>/.lym/area/` and nothing under the operator's Codex home (D10's three criteria).

**ImpactSummary:** One seam field and two Codex members gain an inside-area branch; outside an area the home and its links are unchanged.
