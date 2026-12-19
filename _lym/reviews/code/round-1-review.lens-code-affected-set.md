```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found and whether it is covered**

| Change | Set found | Covered |
|---|---|---|
| `ForAgent`, `AgentConfinement`, `tentConfinement` gain `home`; `readyHome` gains `confined` | production callers, smoke test, `TestForAgent`, `ForAgentUnder` | yes |
| `CreateGoCaches` replaced by `CreateAgentCache` | `createGoCachesAhead`, `PATTERN-sole-parsers`, `overview.md` package tree, `export_test.go` header | yes; `createGoCachesAhead` keeps its old name, as card 2 directs |
| Policy: `agent_cache`, removed Go-cache env and grants, `required: true`, `except`, sizes, toolchain grants, no git config grants | fixture-equality test, `sandboxhub` `env.keep`, `autorunfiles`, `tenternetdoc`, `fittedAgentPolicy`, hub tests, `overview.md`, `tenter-network.md`, `PATTERN-tent-git-writes`, the policy's own comments | all but two policy comments (findings 1 and 2) |
| `session_bytes` 1048576 | `tenter-network.md`, research preamble and index | yes |
| Language `tent` block | `Row` parse, `doc.go`, `languages.md`, `typescript-hub.md`; python, rust and dotnet hub docs (none describes tented cache placement) | yes |
| Tent names dropped in `LineWithEnv` | gate `confinedEnv`, `gaterun`, `driftengine`, rename check, `sourceformat`, `cardverify`, `shuttleengine/doc.go`; `Argv` callers (no tent name passed) | yes |
| Resolved `PATH`, `OuterPath` | `Unwrap`, `ShimLine`, revival, `overview.md`, `shuttleengine/doc.go`, line tests | yes |
| npmrc probe and refusal | `checkStart` callers, `PATTERN-tent-exits`, `shuttleengine/doc.go`, credential tests | yes |
| Operator marks and layer way-forwards | three resolution sites, `refusedStart` doc, `overview.md`, `shuttleengine/doc.go`, `missinglayer.go` header | yes |
| Codex writable roots and template | `TestLoadConfig_Template`, `overview.md`, `codexengine/doc.go`, template comment | yes |
| `lymdirs.AgentCacheRoot` | `lymdirs/doc.go`, `PATTERN-lym-files` (path named only in `lymdirs`) | yes |
| Declared PATTERN changes, `Pattern-Departure:` trailers, stencils | none declared, none present, none changed | not applicable |

**Findings**

1. **LOW, consistency.** `internal/tenting/agentpolicy/grants.yaml:155-156`
   - The `agent-cache` grant's comment says "GOTOOLCHAIN=auto runs a toolchain go downloads into its module cache there". The same change makes this false.
   - A Go hub's tent block sets `GOTOOLCHAIN=local` (`internal/langtable/languages.yaml`, `go` row, `tent.settings`).
   - A hub of another language gets no `GOMODCACHE` under the cache at all.
   - The operator reads this file before approving it. The comment is taken from tenter's fixture, but the parse-equality test ignores comments, so lym's copy can be corrected.

2. **NIT, consistency.** `internal/tenting/agentpolicy/grants.yaml:10`
   - The header says lym "creates the hub's ${agent_cache}; the tools create their caches inside it".
   - lym also creates each `{agent_cache}` tent-setting directory inside it before the start (`tentSettings` through `ensureBeneath`, `internal/tenting/agentcache.go:111-121`).

Outside my lens, for the handler: `confineTaskStart`'s new skip fires on any missing layer, `proc` and `terminal` included, where `skipUnenforced` fired on `namespaces` or `landlock` only. The `Loosened-Check:` trailer on 8825d49ae names only the smoke broker test.

**Tool calls**
1. Grep of `docs`, `contracts`, `plugins`, `pattern`, `README.md` and `tools` for the changed keys and messages: the manifest covered only part of those trees.
2. `overview.md` around its tenting paragraph, plus a grep of the other docs for cache and tent wording: I held only the diff's hunks.
3. Grep of the per-language hub docs and two pattern files for tented behaviour: none of them was in the manifest.
