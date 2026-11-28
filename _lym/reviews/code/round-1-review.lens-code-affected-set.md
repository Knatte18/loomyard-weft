```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads, asserts or describes it and checked whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **`HermeticGitEnv` now sets four more variables** (`internal/gitkit/hermetic.go:68-87`).
   - Production callers: none. The function is only called from `TestMain` files, so production behaviour does not change. Covered.
   - Child processes that inherit the environment:
     - `gitexec.childEnv` strips only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS` (`internal/gitexec/gitexec.go:373-384`), so the new variables pass through.
     - `gitkit.fixtureGitEnviron` appends to `os.Environ()` (`internal/gitkit/gitkit.go:26`).
     - `lymbin` appends to `os.Environ()` (`internal/testkit/lymbin/lymbin.go:171`).
     - The tmuxkit server applies `ServerEnviron(os.Environ())` (`internal/testkit/tmuxkit/tmuxkit.go:455`).
     - The reed spawn applies `scrub.Apply(os.Environ())` (`internal/reedengine/lifecycle.go:467`). The scrubs remove no `GIT_*` variable; my grep found no `GIT_` entries in reedengine or shuttleengine.
     - The only test that builds an environment from scratch is `internal/shuttleengine/codexengine/guards_run_test.go:161`, which does not run git.
     - Covered.
   - Tests that rely on a non-file transport still pass for the reason they state, because `ext` and `http` stay allowed:
     - `ext::` tests: `internal/gitexec/gitexec_unix_test.go`, `internal/fabricengine/pushanchored_integration_test.go:782`, `internal/fabricengine/clone_singlerepo_integration_test.go:845`.
     - `http://127.0.0.1:1` tests: about 20 sites in the grep output.
     - Covered.
   - Tests with https, ssh or scp-style origins:
     - `TestPRReviewGateFailureMail` sets a GitHub https origin (`internal/loomcli/prreview_mail_integration_test.go:78`). https is still refused, so the test is still protected. Covered.
     - `TestHubRepoURL_BindingThenOriginThenError` only reads the URL. Covered.
     - The others only parse URLs or pass them to fakes (`warpbinding_test.go`, `clone_test.go`, `beamcli/pr_test.go`, `pairteardown/teardown_test.go:1565`). Covered.
   - `pattern/PATTERN-test-speed.md:105` says `HermeticGitEnv` is not a gitkit spawn. That is still true. Covered.
   - `cmd/lym/hermeticenv_test.go` keys on the bare name, which is unchanged. Covered.
   - `docs/benchmarks/running-tests.md:25` and `docs/benchmarks/fixture-copy.md:106` describe only the config half. They are measurement reports and are exempt from staying current. Covered.
2. **`TestPRReviewGateFailureMail` drops its own `t.Setenv` calls.** Its doc comment now names only the strand variable, which matches the one `t.Setenv` left. No assertion was removed. Covered.
3. **The new bullet in `pattern/PATTERN-test-isolation.md`.**
   - The `PATTERN.md` one-line summary ("hermetic git and `tmuxkit.Main`") is still accurate. Covered.
   - The bullet claims "for every test". This is not covered; see finding 1.
4. **`internal/gitkit/doc.go` and the `hermetic.go` file header and godoc.** The file header claims "reaches no hosted origin". This is not covered; see finding 2.
5. **Declared PATTERN changes:** the directive declares none, so nothing is checked.
6. **Commit messages:**
   - No `Pattern-Departure:` or `Loosened-Check:` trailers.
   - The `Root-Cause:` trailer on 0981c1079 names the defect: `HermeticGitEnv` set only config variables. Covered.

**Findings:**

1. **LOW, consistency, `pattern/PATTERN-test-isolation.md:10`.** The bullet says `HermeticGitEnv` refuses the transports and prompts "for every test". The same section's first bullet allows packages to skip `TestMain` through an allowlist (`internal/proc/`, `internal/testkit/tmuxkit/`, `internal/testkit/tmuxrec/` and others, at `cmd/lym/hermeticenv_test.go:29-37`). It also exempts packages with no git-spawn token (`cmd/lym/hermeticenv_test.go:45-51,122-125`). Neither group gets the refusal. The bullet should say "for every test binary whose `TestMain` calls it" or similar.
2. **LOW, consistency, `internal/gitkit/hermetic.go:3`.** The file header says the environment "reaches no hosted origin". `GIT_ALLOW_PROTOCOL=file:ext:http` (`hermetic.go:78`) still lets git connect to an `http://` origin on any host. Only https and ssh are refused, which is what the godoc and comments at lines 20 and 69 say correctly. The header should name the refused transports instead of claiming that no hosted origin is reached.

Tool calls:
- One grep of `.md`, `.yaml` and `.tmpl` docs for `HermeticGitEnv`, `Layer B`, `GIT_ASKPASS` and `GIT_ALLOW_PROTOCOL`, plus `GIT_` scrub entries in reedengine and shuttleengine. My context lacked the docs and env scrubs that describe or filter the changed environment.
