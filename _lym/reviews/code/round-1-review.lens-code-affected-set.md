```yaml
lens: code-affected-set
outcome: reported
```

Task: as the code-affected-set lens, trace what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **Kernel items, the `n/a` state and `HubNeeds.Tenting` removed.**
   - Set: `machinesetup` report, items, probe and doc; `machinecli` setup, doc and cli help; both test fakes; `docs/overview.md` package tree and machine section; `docs/getting-started.md:29`; `cmd/lym/sandbox_coverage_test.go`; `PATTERN-cli-cobra.md`.
   - Covered. `machinecli` still imports `tenting`, so the `PATTERN-cli-cobra.md` line stays true.
   - `docs/overview.md:857` and `docs/design/gui/spec.md:88` describe the tenting state's own `n/a`, which stays.
2. **`lym machine restore-bytes`, its stage and `internal/restorebytes` removed.**
   - Set: command registration, group help, package docs, overview tree. Covered.
   - The helpers built for it are not fully covered: the `internal/tenting` package doc is stale (finding 2).
3. **`tent.restore` removed.** Set: `languages.yaml`, `tent.go`, `langtable/doc.go`, `docs/languages.md`, two tests. Covered.
4. **`DefaultTokenPaths`, `StateDirUnder`, `ConfigDirUnder` and `ShippedAgentPolicy` removed.**
   - No name reference is left in code, tests or docs.
   - `githubclient/doc.go` is covered. `tenting.go`'s package doc is not (finding 2).
5. **`docs/tenter-network.md` and `internal/tenternetdoc` removed.**
   - Set: `hub-view.md`, `overview.md`, `PATTERN-tent-exits.md`, `transport.go`, `cold-restore-bytes.md`, the research records and the link allowlist.
   - Links are covered. The content they carried is not (findings 1, 3 and 4), and the allowlist breaks its own comment (finding 5).
   - The research and benchmark mentions stay by the record's rule.
6. **Sandbox tenting gate removed.**
   - Set: `judge.go`, `configrules.go`, `table.go` help, `sandboxcli` help, `sandboxhub/doc.go`, `strandbroker/doc.go`, `PATTERN-strand-broker.md`, `overview.md`, `loom-fragment-run-limits.md`, the board skill, `creelconfig`, `configcli`, `boardcli` and `boardengine` docs, the `strandbroker` and smoke tests.
   - Covered. No text left ties a sandbox write to tenting. `sandboxcli/cli_test.go:30` only parses a command line and still holds.
7. **Test executables written under the fork lock.** Set: two test files, no reader outside them. Covered.
8. **Stencil wording and declared PATTERN changes.** The diff changes no stencil, and the directive declares no PATTERN change.

**Findings**

1. **MEDIUM, design: `pattern/PATTERN-tent-exits.md` (Network section).** The diff deletes the `deny_body` rule, but the shipped policy still has that guard.
   - Evidence: `internal/tenting/agentpolicy/grants.yaml:507` refuses `mcp_servers`, `web_fetch*` and `web_search*`.
   - `TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go` still holds it, by comparing the whole policy with tenter's.
   - The old bullet was wrong for the shipped policy on URL-sourced blocks and did not name `web_search`. The fix is to restate it to match the shipped `deny_body` and cite that test.
   - `_lym/landing/summary.md:17` says only the deleted document and its tests held the rule, which is untrue for the `mcp_servers` and `web_fetch` part.

2. **LOW, consistency: `internal/tenting/tenting.go:27` and `:14`.** The package doc still describes removed parts.
   - Line 27 says "It also answers that shipped policy checked.", which was `ShippedAgentPolicy`, now deleted. The matching line in `policylag.go` was removed.
   - Line 14 describes "a caller that places a cache of its own", which was the restore measurement. `RowTentSettings` now has one caller, inside the package (`internal/tenting/agentcache.go:106`).
   - Fix: delete both sentences.

3. **MEDIUM, design: `internal/githubclient/transport.go:28`.** The way forward in `ErrNoTentRoute` can no longer be followed.
   - It says to set `LYM_GITHUB_API_URL` to "the policy's GitHub API route". The shipped policy has no such route: `grants.yaml` lists only `anthropic` under `trusted`, and its `env.set` does not set the variable.
   - The deleted document was the only current text giving the route's form, its credential file and the variable's value.
   - Fix: name a step that works without the document, such as running the call from a host shell, or say that the hub's `_tenter/grants.yaml` must add the route.

4. **LOW, consistency: `pattern/PATTERN-tent-exits.md:57`.** One clause of the GitHub writes rule now has no test behind it.
   - The clause says the `github` route allows no `git-receive-pack` and `github-api` allows only `GET`. `TestDocPolicyLoads` was its only holder, and none of the tests still cited checks a route's `allow` list.
   - No policy in the tree declares either route.
   - Fix: word it as a condition on a hub policy that adds those routes, and say no test holds it.

5. **LOW, consistency: `internal/lymcwd/docslink_test.go:410-418`.** The new allowlist entry contradicts the list's own comment.
   - The comment says the list holds broken links left "for other tasks to fix" and that "every entry names its owning task". This entry is permanent by design and names no task.
   - Fix: change the comment to admit a kept record's link to a deleted page.

**Tool calls**

1. Read the sandbox section of `PATTERN-strand-broker.md`, `PATTERN-cli-cobra.md`'s module list, `machinecli` imports, the sandbox coverage entry and `strandbroker/doc.go`: the pattern output was cut off, and the others were not read.
2. Searched the tree for prose on the measurement, `deny_body` and the proxy: earlier searches covered symbol names only.
3. Searched the sandbox suites, contracts, plugins, README and hub guides for machine setup, sandbox and tenting text: not searched together before.
4. Read README's confinement section, found by call 3. It names no removed part.
5. Filtered call 2's saved output, which was too large to show.

I created no throwaway repository.
