```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to a goal point of the board entry, and every goal point to its changes. The record has no `Added after Discussion` entries.

**Changes, each with the decision it traces to**
1. Kernel items leave `machinesetup` (`items`, `probe`, `report`, `doc`), the shuttle read leaves `machinecli/setup.go`, with help, tests and the overview text: Remove 1.
2. `restore-bytes`, `internal/restorebytes` and their tests and docs: Remove 2.
3. The `tent.restore` key, its parser, tests and `docs/languages.md` text: Remove 5 (only the measurement used it).
4. `ShippedAgentPolicy`, `DefaultTokenPaths`, `StateDirUnder`, `ConfigDirUnder`: Remove 5. All four came in with 6f505cdba.
5. `docs/tenter-network.md` and `internal/tenternetdoc`: Remove 3.
6. Rewritten references in `transport.go`, `hub-view.md`, `overview.md` and the `PATTERN-tent-exits` rule line and `Held by` lines: forced by 5.
7. The `deny_body` bullet removed from `PATTERN-tent-exits`: only partly forced by 5 (finding 2).
8. `docsLinkAllowlist` entry: forced by 5 together with the rule that benchmarks stay as they are.
9. `judgeTenting`, `isTentingOnRequest`, the tenting facts, help text, docs, `TestJudge`, `decide_test.go` and the smoke test setup: Remove 4.
10. Commit 459652443, in `prebuild_integration_test.go` and `header_linux_integration_test.go`: none (finding 1).

**Decisions, each with the changes that build it**
- Remove 1: change 1. It had only check steps for tenter; the diff shows no tenter install step.
- Remove 2: changes 2 and 3.
- Remove 3: changes 5, 6 and 8.
- Remove 4: change 9. The permit, flag, slug and config write rules stay.
- Remove 5: changes 3 and 4, incomplete in `internal/tenting` (findings 3 and 4).
- Rule "build nothing in its place": met.
- Rule "every other `lym machine` step keeps its behaviour": met. The dropped shuttle config read served only the kernel items.
- Rule "no uninstall, no warning": met.
- Rule "name what is kept": built in the change description.
- Rule "delete the tests, docs and PATTERN entries of the removed part": changes 1–9, over-reached in finding 2 and incomplete in finding 3.
- Rule "research and benchmarks stay": met; the diff touches no file there.

**Findings**

1. **MEDIUM, `scope`**, `internal/gaterun/prebuild_integration_test.go:81` and `internal/viewcli/header_linux_integration_test.go:53-58`
   - Summary: commit 459652443 changes how two tests write executables, to avoid "text file busy". No goal point asks for it, no traced change forces it, and it has no `Pattern-Departure:` trailer.
   - Evidence: neither test touches a removed part. The commit has no body, and `_lym/landing/summary.md` does not mention the change.

2. **MEDIUM, `scope`**, `pattern/PATTERN-tent-exits.md:11-12`
   - Summary: the diff deletes the whole rule on the `anthropic` route's `deny_body`, though most of what it describes still ships. The entry allows deleting only PATTERN text about the removed part.
   - Evidence: `internal/tenting/agentpolicy/grants.yaml:507` still refuses `mcp_servers` and `web_fetch*`, and also `web_search*`. Only the URL-sourced block patterns lived in the deleted document alone.
   - `TestAgentPolicy_MatchesTenterLymAgentTestData` (`internal/tenting/agentpolicy_test.go`) still pins the shipped list to tenter's copy. So the claim in `summary.md:17` that only that document and its tests held the rule is wrong.

3. **MEDIUM, `scope`**, `internal/tenting/tenting.go`, package comment
   - Summary: two sentences that describe only the removed measurement's support are left behind, against "What only these parts use, in `internal/tenting` too".
   - Evidence: "It also answers that shipped policy checked." describes the deleted `ShippedAgentPolicy`. "It resolves those variables for any row and any cache directory too, for a caller that places a cache of its own." describes a caller that no longer exists. 6f505cdba added both, and the diff does not touch the file.

4. **LOW, `scope`**, `internal/tenting/agentcache.go:109-115`
   - Summary: the exported `RowTentSettings` and its `cacheRoot` parameter exist only because the measurement needed them, and they stay.
   - Evidence: 6f505cdba split it out of `tentSettings` for `restoreRequest`. Its one remaining caller is `tentSettings` at `agentcache.go:106`, which always passes `lymdirs.AgentCacheRoot(home)`. The body is still in use, so only the split, the export and the parameter are left over. `summary.md:33` lists the function as kept without saying this.

**Tool calls**
- `git show` of 6f505cdba: what the measurement's own commit added to shared packages; my context held only the current code and the log line.
- `grep` in `internal/machinecli` and `internal/machinesetup`: whether tenting or restore names remain there; my context held only parts of those files. The one `tenting` use left is `tenting.Inside` at `cli.go:173`.

I created no throwaway repository.
