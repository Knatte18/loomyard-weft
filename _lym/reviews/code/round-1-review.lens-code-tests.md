```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens on the amendment, meaning the loomcli smoke-test fold in `81d2d5843`, the battencli seam row and the merge's ratchet numbers.

**Critical behaviours and the tests that pin them**

- **Start reconciles the hub config before reed comes up.** No test pins this now, so the fold lost the coverage. Before the fold, `requireStartRefusal` ran `loom start` on a fresh, unstamped bad-reed pair, and its stamp check proved that start wrote the stamp. Now the `resume reconciles the hub config before arming` subtest writes the stamp first, so every later stamp check passes whether start reconciles or not. No other test asserts the stamp after `loom start`. `smoke_resumearming_test.go` covers `resume` only.
- **`loom resume` reconciles the hub config before arming** (stamp written, lenses default reseeded, reconcile committed, no watchdog or driver): still pinned by subtest `resume reconciles the hub config before arming` of `TestLoomFailedReedUpRefuses` (`internal/loomcli/smoke_prebootstrap_integration_test.go:191-245`). Its stamp check after the fixed resume went from `t.Errorf` to `t.Fatalf`, which is tighter.
- **A bad reed config refuses start for the go and llm seeds with no watchdog or driver spawned:** pinned by `requireStartRefusal`, called from the `go driver` and `llm driver` subtests (`:247-304`). The `llm driver` start now runs on a pair whose status file a previous start already committed, and nothing asserts that the refusal comes from reed Up.
- **`step` refuses with the bootstrap kind:** pinned by `go driver/step refuses with the bootstrap kind` (`:272-291`).
- **A wrong-parent seed refuses with kind `unseeded` and names the way forward:** pinned by `wrong-parent seed` (`:306-`).
- **Battencli's `CommentLintExtensions` is a loom-only nil seam:** pinned by the `intentionallyNil` table in `internal/battencli/wire_seams_test.go`. It is a row in an existing test, not a new test.
- **Merge `02f7784d0` (file-length ratchet numbers):** these come from the parent and are no subject here.

**Narrow tests the diff adds:** none. The fold merges two top-level tests into one and adds no test.

**Findings**

1. MEDIUM, class `design`. Location: `internal/loomcli/smoke_prebootstrap_integration_test.go:263-266` (`requireStartRefusal`).
   - Summary: the fold makes the stamp check after a refused `loom start` vacuous, so nothing tests that start reconciles the hub config before reed Up.
   - Evidence: in the old version (`git show 81d2d5843~1`, lines 255-259) each start ran on a freshly copied, unstamped fixture. In the new version the subtest at `:234-235` stamps the hub before any start runs.
   - The commit message says "Each case keeps its assertions". The assertion's text is kept, but it can no longer fail. No commit in the range carries a `Loosened-Check:` trailer.
   - Fix: give one start case an unstamped hub again. For example, delete the stamp, or start from a fresh copy, before the first `requireStartRefusal`.
2. LOW, class `design`. Location: `internal/loomcli/smoke_prebootstrap_integration_test.go:247-262` and `:298-304`.
   - Summary: `requireStartRefusal` accepts any `ok:false` refusal. The `llm driver` start now runs after the go-driver start has committed a status file (see `sharedbootstrap.go` step 2 and `ownercheck.go:129`, which judges a run only once its status file exists). So the ownership check and the act-rule check now run first, and a refusal from them would still pass a test named for reed Up.
   - Evidence: `start.go` puts `seedAndCommitBootstrap` and `refuseRestart` before `c.reed.Up()`, and the old version gave each seed a fresh pair.
   - Fix: assert that the start refusal comes from reed's config load, for example that the error names the invalid `mouse` value or the reed config file.

Tool calls:
1. Grep for stamp assertions across the loomcli and hubreconcile tests, plus the old `requireStartRefusal` at `81d2d5843~1`. My context had the new file and only the old file's test list, not the old helper body or a repo-wide search for another stamp check.

No throwaway repositories were created.
