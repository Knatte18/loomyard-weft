```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what reads, asserts or describes it outside the changed lines.

**Per change, the affected set found:**

1. **Survival retype loop replaces `pollPaneContains` with `sendKeysLine` and `paneEventuallyContains` in a loop** (`smoke_selvage_keepalive_test.go:169-179`). Covered.
   - `pollPaneContains` still has callers in `smoke_warmpath_test.go:174,191` and `smoke_resume_test.go:315`, so the swap leaves no dead helper.
   - `paneEventuallyContains` already had a caller in `smoke_resume_test.go:311`, and its signature is unchanged.
   - Outside `_lym/` and `.lym/`, no other `.go`, `.md` or `.yaml` file names the subtest, `SURVI` or this file.
   - The subtest doc (`:151-155`) and the file header (`:1-7`) still describe Ctrl-C survival at the idle prompt.
   - The added comment (`:167-168`) agrees with the doc's line about bash ignoring SIGINT at its prompt (`:153`).

2. **New `jobOwnsForeground` wait, keyed on `strings.Fields(smokeReapLaunchCmd())[0]`** (`:190-224`). Covered, with one NIT below.
   - `smokeReapLaunchCmd` (`smoke_test.go:186-196`) still returns `sleep 300` on POSIX, so the job's name is `sleep`.
   - Its doc names only TestSmokeTeardown's reap steps as users. The Selvage test already used it before this diff, so that gap was not introduced here.
   - Reading `#{pane_current_command}` through `display-message` has prior art in `smoke_warmpath_test.go:179` and `lifecycle_integration_test.go:89`. The new code follows the same shape.
   - The Windows claim that the job is a pwsh matches `smokeReapLaunchCmd`'s Windows branch (`smoke_test.go:193`).

3. **Changed Fatalf text** (`:221`, and the new message at `:176`). Covered: no test, doc or fixture asserts either message.

4. **Repository rules.**
   - PATTERN-daemon-wakeups: both waits are bounded at about 10s, and a bounded wait that ends within a minute is outside the rule.
   - PATTERN-test-speed: the tier2 test keeps `tiergate.Require(t, 2)`, waits out no production duration, and its `time.Sleep(100ms)` is not in a tier0 file.
   - PATTERN-test-stand-ins and PATTERN-test-isolation: no new stand-in or kit, and the tmux calls go through `execkit` on the hub's registered key.
   - The extra `display-message` and `send-keys` processes count toward the package's cost baseline. That is the gate's to judge, not this review's.
   - No PATTERN changes are declared, so nothing had to land.

5. **Commit message** (4c3054518).
   - `Root-Cause:` is present and names two defects, both of which the diff touches. Whether the causal claims hold is for the handler and the correctness lens.
   - There is no `Pattern-Departure:` trailer, and none is needed.
   - There is no `Loosened-Check:` trailer. The survival deadline is still 10s, now with 2s attempts, so nothing in the diff widens a check.

**Findings:**

- **NIT · consistency** · `internal/reedcli/smoke_selvage_keepalive_test.go:195`: the foreground wait now relies on the first word of `smokeReapLaunchCmd()` on POSIX being the name of the process that ends up in the foreground. `smokeReapLaunchCmd`'s doc (`internal/reedcli/smoke_test.go:186-190`) does not state that contract. A later change to a wrapper such as `bash -c '…'` would make this wait time out after 10s with no hint why. Evidence: `smoke_test.go:186-196` and `smoke_selvage_keepalive_test.go:195,205`.

No throwaway repositories were created.

Tool calls:
1. A grep of the repository for the subtest name, `SURVI` and the file name, plus Ctrl-C and SIGINT mentions in the reed-panes background and reedengine's doc. My context had no repository-wide search for docs and fixtures that mention the changed test or its messages.
