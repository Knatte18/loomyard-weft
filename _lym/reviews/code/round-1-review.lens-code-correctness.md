```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff changes, I ran one concrete case through the code.

**Per function or branch: the case I ran, and whether it is correct**

1. `HermeticGitEnv` neutral config (`internal/gitkit/hermetic.go:44-48`), case `git ls-remote http://127.0.0.1:1/x` in a plain directory with the neutral global config: refused with `transport 'http' not allowed` (by-hand check on git 2.53.0). **Correct.**
2. `HermeticGitEnv` neutral config, case of a local path or `file://` fixture clone: `protocol.file.allow = always` keeps it working. **Correct.**
3. `HermeticGitEnv`, case where the process inherits `GIT_CONFIG_PARAMETERS="'protocol.allow'='always'"` or `GIT_CONFIG_COUNT=1` with `GIT_CONFIG_KEY_0=protocol.http.allow`: git connected to `127.0.0.1:1` (by-hand check). Command-scope config outranks the global file. The old `GIT_ALLOW_PROTOCOL` outranked both. **Not correct** (F1).
4. `os.Unsetenv("GIT_ALLOW_PROTOCOL")` (`hermetic.go:80`), cases where the variable is unset or set by the operator: removed in both, and a failure panics like the other setup errors. **Correct.**
5. `AllowHTTPTransport` (`internal/gitkit/gitkit.go:77-80`):
   - Case `dir` = a linked worktree such as `PairRecordsSibling` or `PairCodeWorktree`: `git config` without `--worktree` writes the common config, so every worktree of the repository sees the key, as the doc comment says. **Correct.**
   - Case `dir` that is no repository: `Git` fails the test through `tb`. **Correct.**
6. `provokedTransportError` (`internal/fabricengine/executor_test.go:27`), args `-c protocol.http.allow=always ls-remote …`: `subcommand()` (`internal/gitexec/transport.go:139-149`) skips `-c` and its value and returns `ls-remote`. The stderr `Failed to connect to 127.0.0.1 port 1 after 0 ms: Could not connect to server` matches `failed to connect to` (`transport.go:36`), so `IsTransportFailure` still holds. **Correct.**
7. `TestIsTransportFailure_RealGit` (`internal/gitexec/transport_integration_test.go:27`): the key is set in the same `dir` the later commands run in. **Correct.**
8. `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts` (`internal/gitkit/gitkit_test.go:81-111`):
   - Https and http rows: run in a plain `TempDir`, so the global config applies, and the matched phrases are git's own `transport '&lt;name&gt;' not allowed`.
   - Widened row: `git init` and then `AllowHTTPTransport` in the same `dir`, then a lower-cased match on `failed to connect to 127.0.0.1 port 1`. Newer curl wording still contains it.
   - On the old code the http row fails.
   - Gate run of tier 1 `./internal/gitkit`: passed.

   **Correct.**
9. `ownerset_integration_test.go` row `TransportFailureAtPush` (`:350`): the widening happens in setup, before the returned func swaps the URL mid-run, so the later push reads a widened config. **Correct.**
10. `statuspushed_integration_test.go:90`, case where only the push URL is set to the refused port: the key covers every URL of the repository. **Correct.**
11. `pushanchored_integration_test.go:664`, `OriginLookupTransportFailure` row: the hook rewrites `$RECORDS` = `h.PrimeRecords()`, which is the repository widened beforehand, so the later lookup reaches the refused port and reads as a transport failure. **Correct.**
12. `originreconcile_integration_test.go:330`: rows with a non-http `breakURL` (a missing path, a non-repository) are widened too. That does not change their file-transport outcome. **Correct.**
13. `spawn_status_integration_test.go:120`: the lym `loom pusher` child reads the widened repository config through the inherited environment. **Correct.**
14. Remaining call sites in battencli, boardengine, cleanupcli, fabricengine (`add_remoteleftover`, `landing`, `pushclasses`, `remove_localmode`), loomcli and webstercli: each widens the same repository whose origin it then points at `http://127.0.0.1:1`, before the code under test runs. **Correct.**
15. `ext::` tests (`gitexec_unix_test.go`, `clone_singlerepo_integration_test.go:881`, `pushanchored_integration_test.go:699`): each already sets `protocol.ext.allow=always` per command or per repository. That outranks the global `protocol.allow = never`. **Correct.**

**Findings**

- **F1 — LOW, design, `internal/gitkit/hermetic.go:72-82`**
  - Summary: `HermeticGitEnv` unsets an inherited `GIT_ALLOW_PROTOCOL` but leaves an inherited `GIT_CONFIG_PARAMETERS` or `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_n`. Either one outranks the global-file `protocol.allow = never`, so test git under such an environment reaches an http origin again. The comment at `hermetic.go:73` ("refusing every other before it connects") then does not hold. The old `GIT_ALLOW_PROTOCOL=file:ext:http` overrode these keys.
  - Evidence: the by-hand git 2.53.0 check in the manifest. With the neutral config alone the result was `fatal: transport 'http' not allowed`. With `GIT_CONFIG_PARAMETERS="'protocol.allow'='always'"` or `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=protocol.http.allow GIT_CONFIG_VALUE_0=always` it was `Failed to connect to 127.0.0.1 port 1`. `cmd/testtiming/census.go:56-58` shows test binaries do get `GIT_CONFIG_COUNT` from their environment.
  - Fix: strip `protocol.*` entries from an inherited `GIT_CONFIG_PARAMETERS` and `GIT_CONFIG_COUNT` list, or refuse to start when one is present. Plain unsetting would also drop the trace2 key `census.go` passes.

Tool calls: none. The manifest already held every definition and the by-hand git check this lens needed.
