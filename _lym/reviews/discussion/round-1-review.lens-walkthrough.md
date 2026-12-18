```yaml
lens: walkthrough
outcome: reported
```

**Walkthrough lens: each decision run end to end on one concrete case**

- D1, the tenter policy test after the bump: lym's `go.mod` moves to a release after v0.13.0 and `agentpolicy_test.go` compares lym's policy with tenter's fixture. Purpose met, given the dependency Open risks names.
- D2, `lym gate test` from a tented Go session, run as a nested start: lym's nested `forAgent` fills `{agent_cache}`, tenter v0.13.0 sets `TMPDIR`, and `go test` writes `GOCACHE` under the hub cache. Purpose met.
- D3, `GOPROXY` set to `file://~/go/pkg/mod/cache/download` on Neve: the default path exists, and a missing path gets no rule. Purpose met.
- D4, a Codex session in hub lyt: `writable_roots` is a static template list that only expands `~/`, so it has no value it could be handed for a per-hub directory. **Purpose missed.**
- D4, lym creating the subdirectories before each start, when a session has planted a link: the check covers only the cache value, not the subdirectories. **Partly met.**
- D5, C# restore with a package already in `~/.nuget/packages`: `NUGET_FALLBACK_PACKAGES` is set because the path exists; `DOTNET_CLI_HOME` moves NuGet's home into the agent cache. Purpose met, but "the farm row's first-run variables" is ambiguous.
- D5, an untented TypeScript session after the change: the session setting `npm_config_cache=~/.npm/agent-sessions` is removed, so the untented session now uses the host's `~/.npm`. **Purpose missed.** The Rationale says untented sessions stay as they are.
- D6, Neve's PATH entry `/run/user/1000/fnm_multishells/3908242_…/bin`: it resolves through `aliases/default` to `~/.local/share/fnm/node-versions/v22.24.0/installation/bin`, which the `exec` grant covers. The npmrc probe path is `installation/etc/npmrc`. Purpose met.
- D7, a start that reads `/etc/ssl` but not `/etc/apt`: tenter builds one rule per child. Purpose met.
- D8, a tented `git add`: the private home holds no global config, and the commit runs on the host. Purpose met.
- D9, a download refused by a budget in a nested start: the outer proxy's budget applies and its event goes to the orch. Purpose met.
- D10, a machine missing `namespaces`: tenter exits 125, and lym's `refusedStart` names `tenter approve`, not the layer or `shuttle.tenting`. **Purpose missed.**
- D11, a write past 8 GiB in `/tmp`: the place fills up with no space left. Purpose met, but it rests on tenter code.
- D12, docs and preamble: purpose met.
- D13, hub lyt's old approved copy, which declares `tmpdir` and no `agent_cache`: the check start refuses and names the copy and the approval. Purpose met.

**Findings**

1. **MEDIUM, design. D5 (TypeScript row), decision-record.md:80 and :86.**
   - Summary: Removing the row's session setting `npm_config_cache=~/.npm/agent-sessions` changes untented TypeScript sessions. They fall back to the host's `~/.npm` and the `_npx` entries an earlier npx left there. That is the break the setting exists to prevent, and it contradicts D5's own Rationale ("keeps untented sessions as they are").
   - Evidence: `internal/langtable/languages.yaml:257-264`; the comment there reads "so sessions get a cache of their own".
   - Fix: keep the session setting for untented sessions and add `npm_config_cache` to the tent block. Or state the untented change and bound it.

2. **MEDIUM, design. D10, decision-record.md:127-128; Notes, :206.**
   - Summary: On the agent-start path, a refusal under `required: true` goes through `shuttleengine.refusedStart`. That function wraps every tenter refusal with the way forward "review and approve it with tenter approve" and marks it `RefusalOperatorApproval`. tenter's own text says "restore the layer, or drop required: true and approve again".
   - D10's message, which names the layer and `shuttle.tenting`, has no step that produces it.
   - The Notes point at `missinglayer.go`, whose only caller is `HostGitStartRefusal` on the host git path.
   - The D10 acceptance criterion, "the existing refusal test over tenter's output", names no test on this path.
   - Evidence: `internal/shuttleengine/tenter.go:259-263`; `internal/tenting/hostgit.go:158`; tenter v0.12.0 `cli/command.go:569-572`.
   - Fix: name `refusedStart`, or a new branch beside it, as the site that recognises tenter's required-refusal line. Name the row in `TestLaunchInTenter`/`TestRunner_StartsSessionsInTenter`, tier 0, as the criterion's test.

3. **MEDIUM, design. D4 (Codex), decision-record.md:63.**
   - Summary: `codex.writable_roots` is a static shipped list. `configuredWritableRoots` expands only a leading `~/`, so no template value can name one directory per hub.
   - As written, D4 can be met only by naming the shared parent `~/.cache/lym-agent`, which gives up D4's bound that no hub reaches another hub's cache. Or a literal in the template would name the path outside `internal/lymdirs`, against the record's own `PATTERN-lym-files` constraint.
   - Evidence: `internal/shuttleengine/codexengine/template.yaml:7`; `internal/shuttleengine/codexengine/config.go:196-202`.
   - Fix: state the mechanism, for example a placeholder that Codex `Prepare` fills from `lymdirs`, and its bound.

4. **LOW, design. D4, decision-record.md:61-62 and :65.**
   - Summary: lym, on the host for a host-started code run, creates each subdirectory a tent setting names beneath the cache, but the check refuses a link only for the cache value itself. A session can replace a subdirectory such as `go-build` with a dangling link. The host-side creation then fails at every later start of that hub, and the record states no bound for it.
   - Evidence: decision-record.md:61-62; tenter grants-file.md:46-51, where link refusal covers grant paths and not env values.
   - Fix: extend the link refusal to the subdirectories lym creates, or state the bound (one hub's starts fail until the link is removed).

5. **LOW, consistency. D5 (C# row), decision-record.md:77.**
   - Summary: "the farm row's first-run variables" points at `run_settings`, which also hold `DOTNET_CLI_HOME={home}`, `NUGET_HTTP_CACHE_PATH={temp}/nuget-http` and `NUGET_PLUGINS_CACHE_PATH={temp}/nuget-plugins`.
   - Those use the farm placeholders `{home}` and `{temp}`, which a tent setting does not fill (D5 allows only `{agent_cache}` and `~/`), and two of them clash with D5's own values.
   - The variables meant are left for the plan writer to infer.
   - Evidence: `internal/langtable/languages.yaml:118-129`.
   - Fix: list the `DOTNET_*` and `MSBUILDDISABLENODEREUSE` names the tent block takes, or say "the farm row's settings without a placeholder".

Tool calls: 1. `sed` of `internal/langtable/languages.yaml` lines 105-130 and 250-266, the C# farm `run_settings` and the TypeScript session settings with their comments. My context held only grep lines of these rows. No throwaway repository was created.
