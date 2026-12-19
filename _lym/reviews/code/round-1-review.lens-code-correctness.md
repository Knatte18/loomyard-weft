```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's functions, branches and error paths.

**Cases run**

| Function or branch | Case run | Result |
|---|---|---|
| `parseTent` | empty list; `A`; `=x`; repeated name; `{home}`; `/x{agent_cache}`; `{agent_cache}x`; `{agent_cache}/..`; `A=` | correct (`A=` unsets the variable, and no shipped row does it) |
| `parseRow` wiring | `parseTent` error | correct |
| `AgentCacheRoot`, `AgentCacheDir` | two hubs; `Hash8` failure | correct |
| `CreateAgentCache` | empty `boltDir`; no grants file; undeclared placeholder; unreadable file; linked cache; gate config load failure | correct (the caller logs, the resolution refuses) |
| `createHubAgentCache`, `ensureBeneath` | home failure; root is a file; component is a link or file; `dir` equals root; `value` equals `cache` | correct |
| `tentSettings` | gate config absent; load failure; `{agent_cache}` link; missing `~/` path; literal value | correct |
| `forAgent` | no grants file; empty grants file; old policy; declared cache; nested start with an existing cache | correct |
| `readyHome` | unconfined; no Board; home failure; cache absent | correct |
| `readyHome` | `EvalSymlinks` failing with something other than not-exist | **finding 1** |
| `ResolvedPath` | empty entry; dangling entry; relative entry; every entry dropped | correct (every entry dropped falls back to `"$PATH"` on a launch and unsets `PATH` on a code run) |
| `sessionPath`, `revivalPath`, `codeRunPath`, `tentConfinement` | shim lookup failure; shim reached through a link; `ShimDir` empty or set | correct |
| `LineWithEnv` | `TentNames` drop; `OuterPath` empty or set; `Unwrap` of the literal `PATH` word | correct |
| `NodeConfigFiles` | no fnm; unlistable directory; dangling link | correct |
| `NodeConfigFiles`, `checkStart` split | `npmrc` that is a directory | **finding 2** |
| `checkStart` | home failure; credential and Node config both readable | correct |
| `RequiredLayerMissing`, `refusedStart` | required-layer line; dropped-layer line; other refusal | correct |
| `markOperatorStep` and its three sites | doubly wrapped `ErrNeedsOperator`; other error | correct |
| `createGoCachesAhead`, `userHome`, `AgentConfinement`, `operatorLaunchInTenter` | nil home; creation failure | correct |

**Findings**

1. **LOW, design.** `internal/shuttleengine/codexengine/codexengine.go`, `readyHome`, the `filepath.EvalSymlinks(agentCache)` switch.
   A Codex launch over a broken agent cache fails in `Prepare`, ahead of the start's resolution, with an unmarked error that has no way forward. The run therefore does not halt for the operator.
   - Concrete input: the per-hub path is a self-referencing link (`ELOOP`), or `~/.cache/lym-agent` is a regular file (`ENOTDIR`).
   - `createGoCachesAhead` only logs the failure. `readyHome` then returns `codexengine: resolve the hub's agent cache …`, so `checkTenterStart` and `markOperatorStep` are never reached.
   - A Claude launch on the same hub gets the refusal that D4 asks for, marked `RefusalOperatorApproval`.
   - Only a host process can produce this state, since no grant writes the cache's parent.

2. **NIT, design.** `internal/tenting/readprobe.go` `NodeConfigFiles`, with the split in `internal/shuttleengine/tenter.go` `checkStart`.
   If `etc/npmrc` is a directory holding a readable file, the probe walks into it. The paths beneath are not in `nodeConfigs`, so they are classified as credentials and reported with the credential way forward.
   The evidence is the `readTargets` doc comment in `readprobe.go` (it walks a directory's contents) and the `slices.Contains(nodeConfigs, path)` split. The input is contrived.

**Tool calls**
- `grep placeholderPattern` in `internal/langtable`: the regexp `parseTent` relies on was not in the manifest. It matches any `{…}`, so `parseTent` is correct.
