```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff adds or changes, run one concrete input through it and report whether the result is correct.

**What I ran, function by function:**

1. `runServe` (`internal/boardcli/serveopen.go:93-104`):
   - **`boardserve.Run` returns `ErrRunning`:** the code goes through `errors.Is`, then `output.Ok` with `running: true`, and exits 0. Correct.
   - **`Run` returns some other error, such as a failed `MkdirAll` of the state dir:** `outputError` gets the message. Correct.
   - **`Run` returns nil:** `outputSuccess`. Correct.
   - **Overall:** this is a verbatim extraction of the old inline body. `serveOptions` still sets `LockWait: boardserve.DefaultLockWait`, and the signal context is built the same way. Production behaviour is unchanged. Correct.
2. `TestRun_ServeBesideARunningServerReportsItRunning` (`internal/boardcli/serveopts_test.go:90-117`):
   - **The held lock blocks `Run`:** the test takes the lock with `lock.AcquireWriteLock` in the same process, and `Run` asks for it with a 10 ms wait. `internal/lock` wraps `flock.Flock` (`internal/lock/lock.go:27`), and flock(2) locks each open file description, so a second fd in the same process conflicts. `Run` returns `ErrRunning` before it writes the log or state, and the `ReadState` "not found" assertion holds. Correct.
   - **Paths:** the test creates the state dir first. `Run`'s own `MkdirAll` is then a no-op. Correct.
   - **`Register` and `Log`:** `Register` is never reached, and `Log` (stderr) is never written. Correct.
3. `childLanded` → `finalizeDone` (`internal/pairteardown/claim.go:121-143`):
   - **`taskLocation` error:** propagates unchanged. Correct.
   - **No status file:** `state.ReadJSON` gives `fs.ErrNotExist` or found=false, `readStatus` maps it to found=false, and the function returns false, nil. Correct.
   - **History holds Finalize with outcome Done:** returns true. Correct.
   - **History holds Finalize with outcome Stuck:** returns false. Correct.
   - **Overall:** the semantics are identical to the pre-diff body.
4. `TestClaimReads` rows (`internal/pairteardown/claim_test.go`):
   - **`TaskStatusHistory`:** `locationkit.Location(tempdir, "slug", ".")` builds a Location with only `HubPath`, `WorktreeName` and `AnchorRel` set. `writeRunStatus` and `finalizeDone` both derive the path through `shedrun.StatusFile` and `StatusLock`, so the writer and the reader agree. The three expected values match the code. Correct.
   - **`BattenSeedAndStatus`, no seed:** `ReadSeed` reports not seeded, and the read gives false, "". Correct.
   - **`BattenSeedAndStatus`, seed with no status:** `WriteSeed` creates the run dir, `readStatus` reports not found, and the read gives true, "". Correct.
   - **`BattenSeedAndStatus`, seed with a running status:** the read gives true, "running". Correct.
   - **Receiver:** `battenRunState` reads only `t.prime`, so the bare `&Teardown{prime: prime}` is enough. Correct.
   - **`new(expr)` form:** `go.mod` declares go 1.26, which allows it. Correct.
5. `TestRun_RefusalsLeaveTheSessionAndStrandsLive` (`internal/pairteardown/teardown_integration_test.go`):
   - **Step order and undo:** each step undoes its own setup before the next starts. The dirty file is removed before the sibling step, and the stray file before the re-anchor step. That leaves the pair clean, so each refusal is the one its step asserts.
   - **A failing step:** `t.Fatalf` skips that step's undo, but `runSteps` stops at the first failed step, so no later step sees the leftover. Correct.
6. `TestRun_RemovalsEndTheSessionAndRemoveThePair`, first step:
   - **Input:** the board entry is at a run status, there is no batten seed, and there is no Finalize.
   - **Run:** `settleClaim` → `claimClear` → `writeClaim(draft)`, so the entry ends at `StatusDraft`. The assertion matches. Correct.
7. `liveHub`, `runSteps`, `removeFile`, `requireUntouched`:
   - **`liveHub`:** the same sequence as the old inline setup. Correct.
   - **`runSteps`:** stops at the first failed step, as the old loop did. Correct.
   - **`requireUntouched`:** does the old `sessionUp` and strand-live checks in one place. Correct.

No correctness findings.

Tool calls:
- One Bash call read the implementations of `internal/lock`, `locationkit.Location` and `shedrun.WriteSeed`. My context did not show how the lock behaves within one process, what the test Location holds, or whether the seed write creates the run dir.

No throwaway repositories created.
