# Card 19 — claude-area-config

**Create:**
- `plan:internal/shuttleengine/claudeengine#Claude.areaConfigDir` -> `func (c *Claude) areaConfigDir(number int) (dir string, inside bool, err error)`

**Edit:**
- `internal/shuttleengine/claudeengine#Claude`
- `internal/shuttleengine/claudeengine#New`
- `internal/shuttleengine/claudeengine#Claude.accountLaunch`
- `internal/shuttleengine/claudeengine#buildLaunchCmd`
- `internal/shuttleengine/claudeengine#Claude.knownConfigDirs`
- `internal/shuttleengine/claudeengine#UserSetupSource.resolveConfigDir`
- `internal/shuttleengine/claudeengine#TestPrepare_ExportsTheResolvedAccount`
- `internal/shuttleengine/claudeengine#TestLocateSessions`

**Extends:**
- `internal/shuttleengine/claudeengine/doc.go`

**Uses:**
- `internal/areaengine#EngineConfigDir`

**Intent:** D10 for Claude Code: inside an area every account's config directory lives under `<hub>/.lym/area/`, and every lym reader of it resolves the same directory.

`Claude` gains a seam field `areaDir func(name string) (string, bool, error)`; `New` sets it to `areaengine.EngineConfigDir`, and nil, as every hand-built `&Claude{}` in the tests leaves it, reads as outside an area, so the existing tests answer the same when a gate runs them from a pane of an area.
`areaConfigDir` answers the area directory of account `number`: `<area dir>/claude` for the default account, `<area dir>/claude-<n>` for a numbered one, and inside false outside an area.
Inside an area:
- `accountLaunch` maps each account, the default one included, to its area directory and always sets `CLAUDE_CONFIG_DIR` (never the unset form the default account gets outside), ignoring the env module's `CLAUDE_CONFIG_DIR` and `~/.claude`.
- `buildLaunchCmd`'s account statement also sets `CLAUDE_CODE_TMPDIR` to the area root, which `lymtemp.ProcessRoot` answers inside an area (card 1); reed's server spawn already scrubs both names, so they reach a pane only through the launch line (Constraints).
- `knownConfigDirs` answers only the area directories of the registered accounts and the default one, never `~/.claude` or the env module's value, so `TranscriptReader` reads the transcripts the area's sessions write.
- `UserSetupSource.resolveConfigDir` answers the default account's area directory.
The area's Claude config directory installs its own plugins: no host plugin cache path is granted (Constraints), and a local-directory marketplace is read from its path, which `lym area init` puts on the `read` list.
Each account is logged in, and its plugins installed, once inside the area.
Outside an area nothing changes.
`PATTERN-engine-parity`'s manifest tests (`internal/shuttleparity`) keep comparing the two engines' launches; card 20 makes the same change for Codex.

Tests, tier0, together under 0.2 seconds added to one `tier0` run:
`TestPrepare_ExportsTheResolvedAccount` gains rows with an `areaDir` seam answering `/h/.lym/area/claude`: the default account's launch line sets `CLAUDE_CONFIG_DIR='/h/.lym/area/claude'` and `CLAUDE_CODE_TMPDIR`, account 2's sets `/h/.lym/area/claude-2`, and an env module `CLAUDE_CONFIG_DIR` is ignored;
`TestLocateSessions` gains a row whose seam answers inside, finding a session under the area directory and none under a `~/.claude` that holds one.
The real sessions are tier3 (card 20's `TestAreaEngineSessions`).

**ImpactSummary:** One seam field and four Claude members gain an inside-area branch; outside an area every launch and reader is unchanged.
