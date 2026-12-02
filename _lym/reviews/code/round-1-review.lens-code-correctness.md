```yaml
lens: code-correctness
outcome: reported
```

The task was to check, as the code-correctness lens, that each function and branch the diff adds does the right thing on a concrete input, including failure paths.

**Per-function list**
- `traced`, with the counting-run variable unset: it only makes the call. Correct.
- `traced`, in a counting run with a synchronous call: it creates `<root>/<t.Name()>/NNN-verb`, sets `GIT_TRACE2_EVENT` and `GIT_TRACE2_ENV_VARS`, and restores both in reverse order when the call returns. Correct.
- `traced`, in a counting run with the call made from `parkOnHeldLock`'s goroutine: the variables stay set for the whole park, so git the test goroutine runs meanwhile lands in the verb's directory. Incorrect when that git carries no fixture marker (F1).
- `traced` when `MkdirAll` fails from inside `parkOnHeldLock`'s goroutine: `t.Fatalf` is called off the test goroutine. Incorrect (F3).
- `tracedErr`: wraps `traced`. Correct.
- `setEnvForCall`, with a variable that was set before and one that was not: it restores the earlier value or unsets the variable. Correct.
- `parkOnHeldLock`, when the verb returns first, when it never waits, and on the normal path: it fails the test, bounds the failure with a deadline, and releases and joins once through `sync.OnceValue`, with a cleanup on failure. Correct.
- `TestDestructionGate_RefusesOrActsPerCheck`:
  - Containment, ResetPairCode ownership and ResetPairCode dirtiness rows: each asserts the check through `RefusalOf`. Correct.
  - Unforced and forced Remove rows: correct.
  - Forced Remove of `sidecar`: the row stays green with the ownership check removed (F2).
- `TestRequiredSeams_RefuseAVerbBeforeItActs`: it is not parallel, and the seams are restored by cleanup before the parallel tests resume. Pull and Add check the run-record seam first (`coalesce.go:143`, `add.go:247`). Correct.
- `newSyncPair`, `syncForceOrigin`, `requireSyncPushFailure`, the push rows, the Commit flow, the Reconcile and Clone flows, the Merge, HandOver and TakeOver flows: read step by step, and `lym gate test --tier 1 ./internal/fabricengine` passes: 50 discovered, 50 passed, 0 failed. Correct as far as that run shows.
- `builderbudget`: only the cap constant changed. Correct.

**Findings**

F1. MEDIUM, design. `internal/fabricengine/broadlocks_test.go:121-127` together with `broadrig_test.go:70-72,170-177`.
- In a counting run, `traced` keeps `GIT_TRACE2_EVENT` set process-wide while the Pull is parked on the remote-refs lock.
- Meanwhile the test goroutine runs `pushCommitToOrigin`, which calls `mustGit` three times (clone, checkout, push). `mustGit` uses `exec.Command` with no fixture marker.
- So those git processes, and the receive-pack the push starts, are written unmarked into Pull's trace directory and counted as Pull's own processes. That inflates the figure D1 measures.
- Evidence: `mustGit` at `broadrig_test.go:171-176` sets no `Env`. gitkit marks only its own helpers, through `fixtureGitEnviron` at `internal/gitkit/gitkit.go:24-26`.

F2. MEDIUM, design. `internal/fabricengine/broadguards_test.go:160-176`, the row `ForcedRemoveOfAWorktreeTheRepositoryDoesNotRegisterAsAPairIsStillRefused`.
- The row matches only the substring "not a linked worktree of this repo".
- `removeWarpWorktreeDir` gives that same text when git itself refuses: `remove.go:993-996` covers an unregistered target still on disk.
- With the ownership check removed, `git worktree remove --force` on a path the code repository does not register fails, and the row still passes. It does not pin that force never answers ownership.
- It should assert that the error is the gate's refusal, the `remove.go:982` text including the gate's reason, rather than the shared suffix.

F3. LOW, design. `internal/fabricengine/broadrig_test.go:67-69`.
- `traced` calls `t.Fatalf` when it cannot make the trace directory.
- The lock tests call `traced` from `parkOnHeldLock`'s goroutine at `broadrig_test.go:367-370`. `FailNow` off the test goroutine does not stop the test properly; that is Go's documented rule.

Throwaway repositories created: none.

Tool calls:
1. Read the tail of `broadlocks_test.go` and grepped the guard message, `FixtureGitEnv` and the seam checks. The manifest held only the diff hunks of the lock tests, not their bodies.
2. Read the refusal path of `remove.go`, the seam map in `requiredseams.go`, and gitkit's fixture marker. I needed the source of the "not a linked worktree" message and how gitkit marks its git.
3. Ran `lym gate test --tier 1 ./internal/fabricengine`, because the change description says the new tests were never run.
