```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed behaviour, key, name or message, I traced what reads or describes it and checked the diff leaves it right.

**Per change, the set found:**

1. **`HermeticGitEnv` now allows only the file transport.** It writes `protocol.allow = never` and `protocol.file.allow = always` into the neutral global config and unsets `GIT_ALLOW_PROTOCOL`.
   - Every test whose origin is `127.0.0.1:1` or `ext::`, by literal or through the constants `unreachableOrigin` and `refusedOriginURL`. That includes the post-receive hook in `pushanchored` and the lym child in `spawn_status`.
     Covered: each widens the repository it points, or the one command.
   - The `ext::` tests in `gitexec_unix_test.go` and `clone_singlerepo_integration_test.go`. Covered: they already set `protocol.ext.allow`.
   - `pendingteardown` uses a file-path origin, so it needs nothing.
   - `cmd/testtiming/census.go` `traceEnv` sets `GIT_CONFIG_COUNT` for `trace2.maxFiles` only. Nothing breaks.
   - Docs: `hermetic.go` file header and doc, `doc.go`, `pattern/PATTERN-test-isolation.md` bullets. Covered.
   - The `PATTERN.md` index line for `PATTERN-test-isolation` does not describe transports. Nothing to update.
   - `cmd/lym/hermeticenv_test.go` asserts nothing about transports. Nothing to update.
   - No other repository doc, spec or stencil still describes the old allow-list. Covered.
2. **New `gitkit.AllowHTTPTransport`.**
   - Callers: every loopback-http test in the diff. Covered.
   - It lives in a test-support package (`internal/gitkit`), so `PATTERN-test-only-code` is satisfied.
   - Described in `doc.go` and the PATTERN bullet. Covered, apart from F1 below.
3. **Test renamed** from `TestHermeticGitEnv_RefusesHostedOriginsAndPrompts` to `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts`. Nothing anywhere still references the old name. Covered.
4. **Commit messages** of `7e08cb747`, `1e623ac9c` and `5c9d74782`.
   - The `--stat` of `1e623ac9c` and `5c9d74782` matches their subjects.
   - The `Root-Cause:` trailer on `7e08cb747` names the defect: the process-wide `GIT_ALLOW_PROTOCOL` overrides every per-repository key.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer appears, and none is needed for this lens.
5. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings:**

- **F1 — LOW — consistency** — `pattern/PATTERN-test-isolation.md:15`
  - The new bullet says a repository whose origin is a refused loopback http port "takes `gitkit.AllowHTTPTransport`". `internal/gitexec/transport_integration_test.go:27` does not: it gives such a repository the key directly, `{"config", "protocol.http.allow", "always"}`, through `gitexec.Run`.
  - Its imports at lines 7–13 show it does not use gitkit. Nothing would stop it: no file in `internal/gitkit` imports `internal/gitexec`, so there is no import cycle.
  - Either the rule is worded too narrowly, or that test breaks it.
  - Fix: reword the bullet so the repository takes `protocol.http.allow` in its config, through `gitkit.AllowHTTPTransport` where the test uses gitkit. Or make that test call `gitkit.AllowHTTPTransport`.

Tool calls:
1. Grepped `PATTERN.md`, `cmd/lym/hermeticenv_test.go` and the specs tree for transport claims. My context had not read the index line, the guard test or the specs.
2. Grepped for the old test name and any stale allow-list wording, plus the comments beside the `ext::` tests. My context had no repo-wide search for these strings.
3. Ran `git show --stat` on `5c9d74782` and `1e623ac9c`. My context had their messages but not the files they touch.
4. Grepped the imports of `internal/gitexec/transport_integration_test.go` and gitkit's imports of gitexec. This was needed to judge whether the PATTERN bullet could bind that test.
