```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff forces outside the lines it touches.

**Per change, the set found and whether it is covered**

1. `runAttempt` now returns `*FreezeRefusedError` as `err` with exit code -1.
   - `gitrepo/pushretry.go:52,85` only retries a `*GitError`, so a refusal surfaces unretried: covered.
   - `fabricengine/destroy.go:2061-2063` (`seedPushFailureOf`) leaves `GitRan` false for a non-`*GitError`, which is correct because git did not run: covered.
   - `fabricengine/mergestate.go:101-109` swallows only `newPaired` and `weftGitDir` errors, not git errors: covered.
   - The `runCoreWithin` doc says a non-nil err means git could not be run, which a refusal still fits: covered.
2. The git child is now `lym tenter freeze -- git …`, and that changes start failures and exit statuses.
   - doc.go's `# Start retry` section (`doc.go:120-124`): **not covered** (F1).
   - Exit statuses of a git ended by a signal, read by `destroy.go:2063`'s `Killed`: **not covered** (F2).
   - The stall-bound premise in the `runAttempt` comment (`gitexec.go:385-386`): **not covered** (F3).
3. The causes of a refusal as the docs state them: doc.go `# Tented starts`, the `FreezeRefusedError` doc (`freeze.go:45-48`), `pattern/PATTERN-gitrepo-client-boundary.md` and summary.md. **Partly covered** (F4).
4. The `PATTERN.md` line and the background Rule were changed together and agree.
   - No declared PATTERN changes are listed, so nothing is owed under "Declared PATTERN changes landed".
   - The background Rule omits the go-test-binary and off-Linux direct runs (F5).
5. `testmain_test.go` now dispatches tenter's command.
   - The cli-cobra rule's tests (`cmd/lym/clitree_test.go`, `registration_test.go`) walk `newRoot()` only, and a test-file cobra parent is outside them.
   - No other test package dispatches tenter: covered.
6. The `grants.yaml` comments are identical in substance to tenter's `cli/testdata/lym-agent/grants.yaml` at 6fcfd55; only the lym-specific header lines differ, as before. Commit 77fb467's claim matches them: covered.
7. Commit messages carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed: covered.

**Findings**

- **F1 — MEDIUM, design.** `internal/gitexec/doc.go:120-124` and `freeze.go` `gitCommandLine`: start retry no longer covers git while a registration stands.
  - Under the verb, an EAGAIN start of git happens inside tenter.
  - With no matching start, `runDirectly` returns status 126. `runAttempt` then reports it as git exiting 126 with a nil err, so `runSpawning` never retries it.
  - With a matching start, the failure becomes a 125 cgroup refusal (`*FreezeRefusedError`).
  - Either way the doc's promise that "A git start refused for EAGAIN is retried a few times" is false whenever a registration exists.
  - Evidence: tenter `cli/freeze_linux.go` `runDirectly` and `programFailureStatus` (126 for any start error other than not-found), the `child.Start` → `freezeCgroupRefusal` branch, and `gitexec.go` `runSpawning`.
- **F2 — LOW, design.** `internal/gitexec/gitexec.go` `runAttempt`, read by `fabricengine/destroy.go:2063`: a git killed by a signal changes its exit code.
  - Before, such a git surfaced as exit code -1, which `seedPushFailureOf` reads as `Killed`.
  - Under the verb it surfaces as 128 plus the signal number (137 for SIGKILL, for example), so an externally killed seed push is no longer classed as killed.
  - Deadline kills are unaffected, because they set -1 explicitly.
  - Evidence: tenter `freeze_linux.go` `exitStatusOf`, and `destroy.go:2063`.
- **F3 — LOW, design.** `internal/gitexec/gitexec.go:385-386`: the stall comment says an empty trace at the bound means "the remote never answered". Under the verb the bound also covers the verb's work before git starts.
  - That work includes a redirect-paths request of up to 2 s per start whose trees hold the directory.
  - It includes a sequential hold per matching start, each up to the 10 s hold timeout plus 2 s.
  - It also includes up to 2 s of registration judging per dead start.
  - With several matching starts this can reach the 30 s `stallBound`. A healthy remote is then killed and retried as stalled, and that outcome feeds `noteHostOutcome`.
  - Neither the comment nor the bound accounts for this.
  - Evidence: `freeze_linux.go` `runFreeze` loop and `requestHold` (`holdTimeout+requestWait`), `gitexec.go:48` (`stallBound`), `hostgate.go:157-165`.
- **F4 — LOW, consistency.** `internal/gitexec/freeze.go:45-48`, `doc.go` `# Tented starts`, `pattern/PATTERN-gitrepo-client-boundary.md` and `_lym/landing/summary.md` list the refusal causes as a lock, a timeout, an unsettled path and the cgroup.
  - They omit the refusal for a matching start that is orphaned or unsettled, or whose registration lock stays held (`judgeByRegistration`).
  - They also omit an unreadable registration directory, repository or working directory.
  - The orphaned-start refusal is the one the new test drives (`freeze_linux_test.go`, stale registration), and the one that refuses every git in a tree until the operator cleans up.
  - Evidence: tenter `cli/command.go:52-55` and `freeze_linux.go` `judgeByRegistration`, `readRegistrations`.
- **F5 — NIT, consistency.** `pattern/PATTERN-gitrepo-client-boundary.md`, the Repository programs Rule: it says the child runs under `lym tenter freeze` outside a tent while a start is registered.
  - The code also runs git directly off Linux and in a go test binary.
  - doc.go names both exceptions; the Rule names neither.
  - Evidence: `freeze.go` `gitCommandLine`.

No throwaway repositories were created.

Tool calls:
1. Grepped the cobra and tenter-cli uses in tests, doc.go's Start retry section and the pushretry error branching: the callers and the doc section were outside the manifest.
2. Grepped `return false, nil` probes and `ExitCode == -1` readers in gitrepo and fabricengine: needed to find callers that read any error as "no" or branch on -1.
3. Read `fabricengine/mergestate.go:88-112` and `destroy.go:2050-2070`: to confirm what the two hits from call 2 do with a non-`*GitError`.
4. Read the `PATTERN-cli-cobra` rule lines and listed `testkit` and `lymbin`: to judge whether the test-binary dispatch breaks the cli-cobra or test-isolation rules.
