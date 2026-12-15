```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1–F3 code and the new smoke subtest for correctness, through the fix-code-correctness lens.

Findings:

1. **LOW** — `internal/creelcli/smoke_broker_gitshim_test.go`, subtest `ALymVerbsRecordsCommitLandsOnTheRecordsBranch`, the `agentname.StrandNameEnv+"="` prefix.
   - The fixer's own red-check run logged `creel: the keep-warm cap did not resolve, so the broker call takes the default ... agent name "" is invalid`.
   - Emptying the strand name makes this call fall back to the 5 s default cap. The hub's `loadedCapFor(t, brokerWriterRole)` raises the cap to 30 s.
   - The test's own constants (`brokerLoadedCap`, in `smoke_broker_test.go`) say a brokered commit can pass 5 s under load.
   - So the new subtest is the one call here that can time out under a loaded run. Its result is deterministic when the machine is idle.
   - A fix: give the call a strand name that the sandbox guard passes and the keep-warm cap lookup resolves, and add that role to `loadedCapFor`.

Checked with no finding:
- **F1:** the early return now gives `("", true, err)`, so all four callers skip the in-process branch and return `err`.
  - Traced in `recordsgit.go` (`CommitEmptyWithTrailers`, and both `commitWeftLocked` sites) and in `commitweftpaths.go` `commitRecordsPathsHeld`.
  - In `commitWeftLocked` the error text has no "did not match any files", so it is not swallowed into `nothingStaged`.
  - `committed = sha != ""` is false on error. That is harmless, because every caller returns on `err`.
  - Only one test sets `tenting.WorktreeEnv`, `broadhostgitrequest_linux_test.go:417`, and it uses a valid worktree. No existing test relies on the old fall-through.
  - No test pins the new resolve-failure behaviour. By the rubric that is not a finding, because the review named no coverage gap.
- **F3:** `refuseEmbedded(git.Op, facts)` is called at both sites, and `op` is a string compared against `string(HostGitRecordsCommit)`. In `RunHostGitOperation`, `op.Kind` is in scope, and the format arguments (`own.Name, retry, err`) match the `%s: %s: %w` verbs. Nothing in the repository asserts the old texts, because the `stage the other paths` grep hit only `fabriccore/hostrun.go`, which is unrelated.
- **F2:** the red-check was run. With the handler's records switch disabled, the subtest failed (`records-commit outcome=1`). With it restored, the subtest passed, and `git diff` on `handler.go` was empty.

Tool calls made (1 of 6):
1. Read `recordsgit.go` lines 160–215, `commitweftpaths.go` lines 45–62, and a grep for `WorktreeEnv` in the `fabricengine` tests. My context lacked the callers' error handling and the existing tent-mark tests.

No throwaway repositories created.
