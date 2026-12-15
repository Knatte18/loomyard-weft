```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points in the decision record.

**Decisions** (the record has no Decisions section and no `Added after Discussion` entries, so the answer key is the goal points under `## Goal` → `## Idea`):
- G1: confirm the cause first.
- G2: keep a farm server's git off the freeze verb.
- G3: a failed untracked-files listing in a gate run fails or warns visibly instead of skipping at Info.

**Per change → decision**
- C1: `gitexec.SkipFreeze`, the `freezeSkipped` guard in `gitCommandLine`, its line in gitexec `doc.go`, and the `runFarm` call with its doc line (`cmd/lym/farm.go`) → G2.
- C2: `pattern/PATTERN-gitrepo-client-boundary.md`, the rule and background lines → forced by C1, which made the rule's text stale.
- C3: `export_test.go` `SkipFreezeForTest`, and the `FreezeSkipped` row in `freeze_linux_test.go` → forced by C1, as its test.
- C4: `registerStaleStart` moves into `internal/testkit/tenterkit`, and the gitexec test uses it → forced by C5. A second package now needs it, and PATTERN-test-isolation requires a kit for support two packages share.
- C5: `farmrun_integration_linux_test.go` adds `serverRuntimeDir` and registers a start for `TestFarmWorktreeFlowsOnOneLiveFarm` → G1 (deterministic reproduction of the suspected cause) and G2 (its regression test).
- C6: in gaterun, `UntrackedFiles` and `StrayLine` return an error; adds `UncheckedLine`, the `RunAttempt` warnings and `warnUnchecked`, and the `doc.go` line → G3.
- C7: in gatecli, `listUntrackedOrWarn` and `warnUnchecked`; `untrackedBeforeRun` takes the request; the post-run warning is appended to the log in `runTierChecked`; the `listUntracked` signature changes in `run.go`; `farmroute.go` `untrackedFiles` → G3.
- C8: test edits in `strayfiles_integration_test.go`, the `farmroute_integration_linux_test.go` seam signature, and `runTierUnlisted` with its use in `tierrun_test.go` and `tierrun_spawn_test.go` → forced by C6 and C7 (new signatures, and new stderr output on roots that are not git worktrees).

**Per decision → changes**
- G1 → C5. Commit d1e590f1b says the test "reproduces the failure deterministically" and carries a `Root-Cause:` trailer. `_lym/landing/summary.md` says that on the base the test reproduces the reported failure (tier7 exits 0; want 1).
- G2 → C1, with C2 to C5 forced by it.
- G3 → C6 and C7, with C8 forced by them. G3 allows fail or warn; the diff chose warn.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none; my context already held everything this lens needed.

Throwaway repositories created: none.
