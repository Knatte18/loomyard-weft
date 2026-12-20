```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/tenting/agentpolicy_hub_linux_test.go`.

**Each function or branch, the case run, and the verdict**

1. **Shared setup in `TestAgentPolicy_ATaskSessionInAHub`.** Case: `configengine.Set` fails. `Fatalf` fires before any session exists, which is correct. Case: `confineTaskStart` skips on a kernel with no Landlock layer. The parent skips before any `t.Run`, and no step runs. Correct. Case: `PlaceholderHubDir` differs from the hub. `Fatalf` fires, which is correct.

2. **Step `ReadsTheHubAndWritesItsWorktreeAndIndexAlone`, read and write part.** Case: `Check` returns an error, such as a lock timeout. `Fatalf` ends the step, so the index part is skipped. `t.Run` returns false and the parent returns. This is the "a failed step ends its flow" the entry asks for. Correct. Case: `Readable` is empty. The exact `slices.Equal` against both paths reports it. Correct. The probe removes `absent.txt` (tenting.go:761), so the worktree is left as it was. Correct.

3. **Same step, index and refs part.** The code commits `tracked.txt` after the session started, where the old test committed before `confineTaskStart`.
   - The new commit's objects and refs land in directories whose grants are path-based and were fixed at start. That is the same refusal surface as before.
   - The commit runs under the test `HOME` that `confineTaskStart` set, where the old one ran under the real `HOME`. Git identity comes from the hermetic test environment, and the summary reports the flow passed in full on Neve.
   - Case: `LookPath` fails. `Fatalf` fires, as in the old test.
   - Case: update-ref writes the branch in the records store. Both the `errors.Is` check and the `BranchExists` check report it, once per store.
   - Case: `git rm --cached` is refused. `Fatalf` fires, which is correct.
   - The `err` reuse (`:=` with the new `git` on the left, then `=` in the loop) compiles and shadows nothing.
   - The sibling pair and the go language row are now present here. The row sets only start environment variables (agentcache.go:86–106), which git ignores.

   Correct.

4. **Step `CodeItStartsWritesTheWorktreeAndNotTheAccount`.**
   - `t.Setenv(InsideEnv, "1")` and `t.Setenv("TMPDIR", "/tmp")` are scoped to the subtest. They are restored before steps 3 and 4, which therefore run with the `InsideEnv=""` that `confineTaskStart` set, as the old tests did. No `t.Parallel` exists in the chain, so `t.Setenv` cannot panic.
   - The login stand-in's `t.Cleanup` now runs at the subtest's end, and no later step reads that file.
   - Case: `ForAgentUnder` returns an error. `Fatalf` fires.
   - Case: the login stand-in equals the real login file. `Fatalf` fires.
   - Case: the account write is not refused. The `ErrRefused` plus "Permission denied" check reports it.

   Correct.

5. **Step `RunsTheRmWrapperClaudeCodeWrites`.**
   - The `account/probe` file that step 2 left behind lies outside `rm-guard/session` and `elsewhere`.
   - Case: the wrapper in `rm-guard/session` fails. `Fatalf` fires.
   - Case: the victim survives. `Stat` reports it.
   - Case: the wrapper in `elsewhere` runs. The refusal check reports it.
   - `tracked.txt`, left untracked by step 1, does not touch `victim.txt`.

   Correct.

6. **Step `ABashOnASocketReadsNoStartupFileOfTheUser`.**
   - It runs last, so the `.bashrc` it writes reaches no later step.
   - It inherits `os.Environ()` with `TMPDIR` and `InsideEnv` already restored by step 2's subtest end, which matches the old test.
   - The sockets close through `t.Cleanup`, and `defer cancel()` runs in the closure.
   - Case: bash prints the `.bashrc` line on stdout. The stdout is then not exactly `ran\n`, so the step reports it.
   - Its `t.Run` result is ignored, which is fine because it is the last step.

   Correct.

7. **Early return pattern `if !t.Run(...) { return }`.** Case: a step skips. `t.Run` returns true, so the flow goes on, which is right for a skip. Case: a step fails. The flow returns. Correct.

**Findings:** none. Every branch and error path I ran gives the right result and leaves no state that changes what a later step asserts.

**Tool calls:**
- Read `internal/tenting/tenting.go` lines 760–840, the bodies of `Check`, `CheckLine` and `runCheck`. The manifest held only their line numbers, and I needed whether the probe leaves `absent.txt` behind and how a refusal surfaces.

No throwaway repository was created.
