```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. For each decision, I traced the code that already runs over the state it changes and checked whether the change survives it.

**Paths traced, per decision**
- D4: `tenting.forAgent` → `createGoCaches(sections.envSet)` (tenting.go:368). The record replaces its source. Survives.
- D4: `Runner.createGoCachesAhead` → `tenting.CreateGoCaches` reads env.set before `engine.Prepare`, at launch (tenter.go:607), open (open.go:207) and relaunch (relaunch.go:66). **Breaks**; the record is silent on this path.
- D4: `codexengine.configuredWritableRoots` drops a root that does not exist (config.go:196-218). **Breaks** together with the path above.
- D5: the TypeScript row's session setting `npm_config_cache=~/.npm/agent-sessions` is read by every session, tented or not (languages.yaml:257-264). **Breaks**: untented sessions change.
- D5: `tentConfinement` merges env for session starts and code runs (tentaccount.go:228-256). Survives; the tent block can join this merge.
- D6: code runs use `codeRunPath` → `env["PATH"]` from this process's PATH (tentaccount.go:206-218). Survives; resolution fits there.
- D6: session and revival lines go through `Confinement.LineWithEnv` → `PATH=&lt;shim&gt;:"$PATH"`. The pane shell expands `$PATH` at run time (paneline.go:61-62, 79-80). **Breaks.**
- D2: `startTempDir` and `emptyAccountDir` inside a tent take `os.TempDir()` only when it lies directly under lym's temp root (tenting.go:493-526). **Breaks** under v0.13.0's nested `TMPDIR`.
- D10: a tenter refusal of an agent start goes through `shuttleengine.refusedStart`, whose way forward is "approve it with tenter approve" (tenter.go:262-264). `MissingLayer` is used only by `HostGitStartRefusal` (hostgit.go:158). **Breaks**: the record points at the wrong path.
- D13: the old-copy refusal fits beside `forAgent`'s older-policy refusal (tenting.go:390-393). Survives.
- D7, D8, D11: policy-file changes only; no lym code path rewrites them. Survives.

**Findings**

1. **MEDIUM, design, D4.** Before an engine prepares a launch, open or resume, the Codex writable root for the per-hub cache does not exist yet.
   - `createGoCachesAhead` runs before `Prepare` on all three paths "since an engine may name only the folders that exist as writable". It creates what env.set names.
   - After D4, env.set has no `GOCACHE`/`GOMODCACHE`, so it creates nothing.
   - D4 moves creation into the start's resolution, which runs after `Prepare`. `configuredWritableRoots` drops the missing root.
   - The first Codex session of a hub therefore gets no writable root for its agent cache.
   - Fix: D4 should state that the existing pre-`Prepare` creation is re-sourced to the agent cache and the tent block's subdirectories.
   - Evidence: shuttleengine/tenter.go:652-668, open.go:207, relaunch.go:66, codexengine/config.go:196-218, tenting/grantssections.go:85-89.

2. **MEDIUM, design, D6.** The resolved `PATH` never reaches a session start.
   - A session or revival line sets `PATH=&lt;shimDir&gt;:"$PATH"`, and the pane's shell expands `$PATH` when the line runs.
   - lym's Go process never holds that `PATH`, so the fnm `/run/user/...` entry passes through unresolved.
   - Only code runs set `env["PATH"]` from lym's own process.
   - D6's purpose, Node reachable in a tented session, is not met for sessions.
   - Fix: D6 should say where a session line's `PATH` is resolved, for example by replacing `outerPathTail` with the resolved value.
   - Evidence: tenting/paneline.go:29, 61-62, 79-80; shuttleengine/tentaccount.go:206-218, 249-251.

3. **MEDIUM, consistency, D5.** Removing the TypeScript row's `npm_config_cache=~/.npm/agent-sessions` changes untented sessions.
   - That session setting exists so that "sessions get a cache of their own" against npx running a package an earlier npx left under `_npx`.
   - Untented sessions read it too. Once it goes, they share the host's `~/.npm` again.
   - That contradicts D5's rationale that the tent block "keeps untented sessions as they are".
   - Fix: keep the session setting for untented sessions, or state the regression and its bound.
   - Evidence: internal/langtable/languages.yaml:257-264.

4. **MEDIUM, design, D10.** The record names the wrong refusal path.
   - Under `required: true`, tenter's refusal of an agent start reaches `shuttleengine.refusedStart`. That marks it `RefusalOperatorApproval` and gives the way forward "review and approve it with tenter approve", which cannot fix a missing layer.
   - The Notes point at `missinglayer.go`, whose `MissingLayer` only `HostGitStartRefusal` calls.
   - D10's acceptance criterion names "the existing refusal test over tenter's output" but no test.
   - Fix: D10 should name `refusedStart` as the site that recognises tenter's `required: true` refusal (its line begins "tenter: the grants file sets required: true, and a layer is missing:"). Its criterion should name the `ARefusedStartStartsNoSession` neighbourhood of `TestRunner_StartsSessionsInTenter`, tier 0.
   - Evidence: shuttleengine/tenter.go:259-264; tenting/hostgit.go:156-160; tenter@v0.12.0 cli/command.go:569-572; shuttleengine/tenter_test.go:242.

5. **MEDIUM, design, D2.** `startTempDir` misreads v0.13.0's nested `TMPDIR`.
   - Inside a tent it takes the caller's `TMPDIR` only when that lies directly under lym's temp root. Otherwise it creates `lymtemp.SessionDir` under the temp root.
   - `emptyAccountDir` builds the stand-in for `${account_dir}` inside a tent there, and the shipped policy declares that placeholder.
   - tenter v0.13.0's nested `TMPDIR` is a fresh directory under `/tmp`, not under the temp root. So a nested start falls to creating directories under lym's temp root.
   - That contradicts D2's "writes only its own temporary directory and the hub's agent cache". The record is silent on it, and Scope Out leaves only `${tmpdir}`'s removal to the bump task.
   - Fix: D2 should state where the inside-tent account stand-in goes once `TMPDIR` is tenter's.
   - Evidence: tenting/tenting.go:401-407, 493-501, 512-526; grants.yaml:55, 115; tenter design-nested-start-private-tmp-dir.md, Goal.

Tool calls:
1. grep for creators of the env.set caches, `PATH` builders and session-settings readers: my context lacked the second cache creator and the pane-line `PATH` code.
2. Read of shuttleengine/tenter.go:600-680, tentaccount.go:195-260, paneline.go:20-80 and grantssections.go:75-122: the bodies of those paths.
3. Read of languages.yaml:254-266, codexengine/config.go:196-222, open.go:200-210, relaunch.go:60-70, and a grep of grants.yaml placeholders: the npm setting's reason, the Codex root filter, the pre-launch callers and whether the policy declares `account_dir`.

No throwaway repository was created.
