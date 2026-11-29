---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitkit/hermetic.go:80
    summary: HermeticGitEnv unsets an inherited GIT_ALLOW_PROTOCOL but leaves an inherited GIT_CONFIG_PARAMETERS or GIT_CONFIG_COUNT list, and either one outranks the neutral global config's protocol.allow = never, so test git under such an environment reaches a plain http origin again
    fix: "In HermeticGitEnv, next to the os.Unsetenv(\"GIT_ALLOW_PROTOCOL\") call, also unset GIT_CONFIG_PARAMETERS (no production or test code in the repository sets it; git sets it for the children of a `git -c` parent). Do not unset GIT_CONFIG_COUNT wholesale, because cmd/testtiming/census.go traceEnv passes trace2.maxFiles to test binaries through it. Instead rewrite the GIT_CONFIG_COUNT / GIT_CONFIG_KEY_<n> / GIT_CONFIG_VALUE_<n> set without any entry whose key, lower-cased, starts with `protocol.`, renumbering the kept entries and resetting GIT_CONFIG_COUNT, and unset the dropped KEY/VALUE variables. Extend the comment above the unset to say that these command-scope variables outrank the neutral config's protocol keys, which is why they are cleared."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gitkit/gitkit_test.go:81
    summary: No row fails if HermeticGitEnv stops clearing an inherited transport override; the GIT_ALLOW_PROTOCOL LookupEnv check passes whenever the variable simply never reached the test binary, which is every normal run
    fix: "In TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts (package gitkit), add a row that re-executes the test binary the way internal/gitkit/rundir_integration_test.go:52 does: exec.Command(os.Args[0], \"-test.run=^TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts$/^HTTPIsRefused$\") with cmd.Env = append(os.Environ(), \"GIT_ALLOW_PROTOCOL=file:http\", \"GIT_CONFIG_PARAMETERS='protocol.allow'='always'\", \"GIT_CONFIG_COUNT=1\", \"GIT_CONFIG_KEY_0=protocol.http.allow\", \"GIT_CONFIG_VALUE_0=always\"), and assert the child exits 0. The child's TestMain runs HermeticGitEnv first, so its HTTPIsRefused row passes only when every one of those overrides is cleared. Guard the re-exec row so the child, which runs only HTTPIsRefused through the -test.run filter, never re-executes again. The GIT_CONFIG_* part depends on F1's fix."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-isolation.md:15
    summary: The new bullet says a repository whose origin is a refused loopback http port takes gitkit.AllowHTTPTransport, but two tests in the diff widen http another way, provokedTransportError through `git -c` and TestIsTransportFailure_RealGit through a raw config key
    fix: "Reword lines 15-16 of pattern/PATTERN-test-isolation.md so both transports read the same way: a repository whose origin is a refused loopback http port takes `protocol.http.allow`, set by `gitkit.AllowHTTPTransport` or in its config, and an `ext::` origin takes `protocol.ext.allow`; either key goes in that repository's config or on one command's `git -c`. Leave the two tests unchanged."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:14
    summary: Two claims in the change description do not hold. Line 14 says git still reports `connection refused`, but on this host git 2.53.0 prints `Failed to connect to 127.0.0.1 port 1 after 0 ms - Could not connect to server`. Line 23 says the http row fails on the old code, but there the test stops at the GIT_ALLOW_PROTOCOL check before any row runs
    fix: "In _lym/landing/summary.md, change line 14 to say git still reports a failed connection to the refused port (`failed to connect to`), which gitexec.IsTransportFailure classifies as a transport failure. Change line 23 to say that on the old code the test fails at once, because GIT_ALLOW_PROTOCOL is set, and that without that check the http row would fail too, because git connects instead of refusing the transport."
---

### [LOW] Inherited command-scope git config re-widens the transports

**Location:** `internal/gitkit/hermetic.go:80`

**Issue:** The transport limit now lives in the global config layer, which `GIT_CONFIG_GLOBAL` points at the neutral file.
Command-scope config outranks that layer.
I checked this by hand with git 2.53.0 and the neutral protocol keys:

- With nothing else set, `git ls-remote http://127.0.0.1:1/x` fails with `fatal: transport 'http' not allowed`.
- With `GIT_CONFIG_PARAMETERS="'protocol.allow'='always'"` set, the same command connects and fails with `Failed to connect to 127.0.0.1 port 1`.
- With `GIT_CONFIG_COUNT=1`, `GIT_CONFIG_KEY_0=protocol.http.allow` and `GIT_CONFIG_VALUE_0=always` set, it also connects.

The old `GIT_ALLOW_PROTOCOL=file:ext:http` overrode both of these routes.
The diff already unsets an inherited `GIT_ALLOW_PROTOCOL`, and its comment gives the reason: an inherited value would override the keys.
The same reasoning applies to these two variables, and the diff leaves them alone.
So the comment's claim that the keys refuse every transport but file "before it connects" fails in such an environment.
`cmd/testtiming/census.go:56-58` shows that test binaries do receive a `GIT_CONFIG_COUNT` list from their parent.
That one carries only `trace2.maxFiles`, so the fix has to keep it.
In normal runs the exposure is small, so the severity is LOW.

### [LOW] Clearing an inherited override is pinned by no row

**Location:** `internal/gitkit/gitkit_test.go:81`

**Issue:** The test asserts that `GIT_ALLOW_PROTOCOL` is unset in the test binary.
In a normal run nothing outside the binary sets the variable, so the assertion holds even when the `os.Unsetenv` call at `internal/gitkit/hermetic.go:80` is deleted.
It tells the new code from the old only because the old code set the variable itself.
No row drives the case the unset exists for, an override inherited from outside.
F1's command-scope variables are uncovered in the same way.

### [NIT] The PATTERN bullet names one opt-in for http, and the diff uses three

**Location:** `pattern/PATTERN-test-isolation.md:15`

**Issue:** For http the bullet names only `gitkit.AllowHTTPTransport`, and for `ext::` it allows both the repository config and `git -c`.
`internal/fabricengine/executor_test.go:27` widens http with `git -c protocol.http.allow=always`.
`internal/gitexec/transport_integration_test.go:27` sets the raw key in its scratch repository.
Both are sound, and both read as breaking the rule as written.

### [NIT] Two claims in the change description

**Location:** `_lym/landing/summary.md:14`

**Issue:** On this host, curl's message for the refused port is `Could not connect to server`, not `connection refused`.
`IsTransportFailure` still classifies it, through its `failed to connect to` phrase (`internal/gitexec/transport.go:36`).
The new test also asserts that phrase, not `connection refused`.
The second claim is at line 23.
With the old `HermeticGitEnv`, the test's `os.LookupEnv("GIT_ALLOW_PROTOCOL")` check calls `t.Fatalf` before the table runs, so the http row never runs there.

## Rejected

- code-scope F-scope-1 (NIT, per repository rather than per command): the Goal asks for "a way to widen the list for their own git commands", and every widened repository belongs to one test.
  The entry's "per-command seam" is its reasoning about why `t.Setenv` cannot work, not a mechanism it requires.
  A per-command environment seam would need a test-only hook in production code, which `PATTERN-test-only-code` bars, and the change description gives that reason.
  This is not a defect.
- The opt-in in `remove_localmode_integration_test.go:265` cannot be told apart from a refused transport, because the test asserts that origin is never asked.
  It is harmless, and no test reads the difference.
- The proxy dependence of the `failed to connect to 127.0.0.1 port 1` phrase: a proxy without a `no_proxy` exemption makes the row fail, and never pass falsely.
  Every existing loopback test shares that dependence.

## Focus departures

None. The verdict on each focus entry:

- Bypass routes: `GIT_CONFIG_PARAMETERS` and `GIT_CONFIG_COUNT` bypass the keys (F1).
  `GIT_CONFIG_GLOBAL` is set, so a child that replaces `HOME` changes nothing.
  Repository-local keys are the intended opt-in.
- Every tier and every indirect origin: a search of every `.go` and non-Go file under `internal` and `cmd` found each `127.0.0.1:1` and `ext::` origin, including the ones set through constants, the post-receive hook and the lym child.
  Each one widens the repository or the command its git reads, and every such test is tier 1.
- Broad failure assertions: none can pass on a refused transport, because `IsTransportFailure` does not classify `transport 'http' not allowed`.
- `AllowHTTPTransport` scope: the doc comment's claim that the key reaches every worktree holds.
  No widened repository is shared with a row that expects the refusal.
- The replaced test: the https check is kept, and the allow-list value check is replaced by the unset check the entry asks for.
  It is not loosened.
  The matched phrases hold on git 2.53.0, apart from the gap in F2.
- Documents: they match the code, apart from F3 and F4.
  No other repository document describes the old allow-list.
