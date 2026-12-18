```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write or read each piece of state the record changes. I used one call per lookup.

**Findings**

1. **BLOCKING — D5 (and D4): the move from `env.set` to session settings misses code runs started from the host.**
   - D5 moves `GOCACHE`, `GOMODCACHE` and `GOPROXY` out of the policy's `env.set` into the language row's `session.settings`. It claims the settings reach "a session's start and a nested code run's start alike".
   - Session settings reach a process only through `hubgeom`'s `sessionEnv`, which `paneEnv` calls to build an agent pane's environment.
   - A tented gate tier that lym starts from the host goes through `CodeRunConfinement` in `internal/gatecli/tenting.go`, and that path never calls `paneEnv`. So are the other code runs lym drives outside a session.
   - Today `env.set` covers both kinds of start. After D5, a host-started tented Go tier gets go's default `GOCACHE` inside the private home (tmpfs, cold) and the default `GOPROXY`. It never reaches the file proxy or the agent cache.
   - The same gap hits every language row's cache variables under D5.
   - The record never names how a host-started code run gets `{agent_cache}` values.

2. **BLOCKING — D5: session settings also apply to untented sessions.**
   - `paneEnv` and `sessionEnv` layer `Session.Settings` into every agent pane of the hub, whether tenting is on or off.
   - Moving the Go cache variables there points every untented session at `~/.cache/lym-agent/<hub>` and `GOPROXY=file://…`, with `GOTOOLCHAIN=local`.
   - That breaks the `closed-area` aim: "without it, it works as it does today".
   - There is a second problem. `expandHome` expands only a leading `~/` and knows no `{agent_cache}` token, so it has no tent context to fill the token from.
   - The record says nothing about either.

3. **MEDIUM — D2: lym's own TMPDIR logic and the docs that describe it.**
   - `internal/tenting/tenting.go` has `PlaceholderTmpdir`, `startTempDir` and `Confinement.TempDir`. Inside a tent, `startTempDir` takes the session's `TMPDIR` only when it lies directly under lym's temp root.
   - D2 drops `${tmpdir}`. The plan will find these paths, so they are not the finding.
   - The finding is `docs/overview.md`: it states that the session takes a directory under lym's temp root as `TMPDIR`, swept with the run directory. No acceptance bullet makes that doc true again.

4. **MEDIUM — D4 and D5: `docs/overview.md` goes false and has no Review bullet.**
   - It says lym "creates the Go build and module caches that `GOCACHE` and `GOMODCACHE` name in the policy's `env.set`". It also says "the shipped policy points them at the sessions' own caches under `~/.cache/lym-agent`, apart from the host's".
   - Both are false after D4 and D5.
   - `createGoCaches(sections.envSet, …)` in `tenting.go` finds its directories by reading `env.set`. Once D5 empties those keys it silently creates nothing, so D4's "lym creates it before each start" needs a new source.

5. **MEDIUM — D4: the Codex engine still writes the old machine-wide caches.**
   - `internal/shuttleengine/codexengine/template.yaml`'s `writable_roots` lists `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod`.
   - `PATTERN-engine-parity` asks a role to get the same reach on every engine, so a Codex session keeps the machine-wide planting reach D4 removes.
   - The record does not mention it. Codex is parked, which lowers the urgency but not the parity rule.

6. **LOW — D6: the `PATH` rewrite meets the git-shim ordering.**
   - A tented session's `PATH` starts with the git-shim directory, and every code run's `PATH` leaves it out (`tenting.Argv`, `docs/overview.md`).
   - D6 rewrites `PATH` entries that are links. The record does not say the rewrite keeps the shim first, or runs before the shim is added.
   - A shim directory that is a link would be resolved away.

7. **LOW — D10: the "not enforced" paths go unused.**
   - With `required: true`, tenter never prints its "not enforced" line for this policy.
   - `notEnforcedPrefix`, `LayerNames` and `KernelEnforces` in `tenting.go`, and `internal/machinesetup`'s probe, still read it. They survive but stop being reached for this policy.
   - The refusal under `required` is a different line from the one `MissingLayer` reads. The record's plan note says so; it holds.

**Paths traced**

| Decision | Path | Result |
|---|---|---|
| D2 | `startTempDir` / `PlaceholderTmpdir` / `Confinement.TempDir` | removed by D2; the doc in `docs/overview.md` goes false (finding 3) |
| D2 | `internal/sandboxhub/runner.go` strips `TMPDIR` | survives |
| D2 | `internal/testkit/testmain` sets `TMPDIR` | test-only, survives |
| D4 | `createGoCaches` reads `env.set` | breaks silently (finding 4) |
| D4 | Codex `template.yaml` `writable_roots` | breaks parity (finding 5) |
| D4 | `docs/overview.md` cache paragraph | goes false (finding 4) |
| D5 | `hubgeom.paneEnv`, `sessionEnv`, `expandHome` | reaches untented sessions and cannot fill the token (finding 2) |
| D5 | host-started tented gate tier via `gatecli` `CodeRunConfinement` | never gets session settings (finding 1) |
| D6 | git-shim-first `PATH` in `tenting.Argv` | unstated ordering (finding 6) |
| D8 | git-config grants | no lym path writes them; survives |
| D10 | `MissingLayer` | survives; the new refusal line is separate |
| D10 | `notEnforcedPrefix`, `LayerNames`, `KernelEnforces` | unreached for this policy (finding 7) |
| D1, D3, D7, D9, D11, D12 | — | no lym code path writes or reads the state they change beyond the policy files and docs named; survive |

**Tool calls**

1. Grep for `lym-agent` in the code and docs: my context lacked the other users of the agent cache paths.
2. Grep for session-settings and `TMPDIR` readers: I needed to know who consumes `Session.Settings` and `TMPDIR`.
3. Read of `hubgeom.sessionEnv` and the cache and `TMPDIR` paragraph of `docs/overview.md`: I needed how settings are layered and what the doc states.
4. Read of `internal/tenting/tenting.go`, its constants and function list: I needed the `TMPDIR` and `createGoCaches` handling and the not-enforced paths.
5. Grep for `sessionEnv` and `paneEnv` callers: I needed to know whether session settings reach code runs.
