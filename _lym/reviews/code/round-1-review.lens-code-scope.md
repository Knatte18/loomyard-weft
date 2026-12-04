```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision record's Goal points and its Added-after-Discussion entry.

**Decisions (Goal points and added entries) → changes that build them**
- G1 "Seen": the named farm-only failures (proc `TestRunMemoryCapped`, gitkit `TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun`, tmuxkit `TestSetEnv/temp_directory_lands_under_TMPDIR`, gaterun `TestRunAttempt/CallerCancelEndsTheAttempt`, testcover `TestRunAlone/MemoryCapped`) → C1 covers gitkit and tmuxkit, C2 covers proc and testcover, C3 covers gaterun.
- G2 "Cause found for the temp-directory failures" (GOTMPDIR) → C1.
- G3 "Aim": everything runs on the farm and passes there → C1, C2 and C3 in part. Two tests still fail in the after runs (see F1), and 10 dotnet tests do not run on the farm (see F2).
- G4a Idea: whole tier0, tier1 and tier2 farm runs, listing every test that fails or skips there but passes locally → no code. The summary's "Test results on the farm" table and "Skips on the farm" list carry it.
- G4b Idea: fix the farm environment, or the test that assumes the local one → C1 fixes the environment, C2 fixes the tests, C3 fixes production code that a loaded run exposed.
- G4c Idea: a difference the farm cannot remove becomes a named skip → no code change. The summary lists the existing skips with their reasons. The dotnet skip is a difference the farm can remove (F2).
- G4d Idea: prove it with the same whole farm runs, every failure gone, and put both lists in the change description → the summary has both lists, but the after runs still show failures (F1).
- A1 "Added after Discussion: Measurement calls" → no code. The summary's runs (three farm runs before and three after, a local whole tier0 run, a targeted local run of proc, testcover and gaterun) fit the allowance. I cannot check the call count of at most 15 from the diff.

**Changes → decision**
- C1, farmserve leaves GOTMPDIR unset (`internal/farmserve/golang.go`) → G2 and G4b. The edits to `doc.go`, `language_test.go` and `runner_integration_linux_test.go` are forced by it: the doc and the test expectations would otherwise state the old setting.
- C2, the memory-cap tests (cap 256 MB, `GOMAXPROCS=2` and the child's stderr in the failure message, in `internal/proc/memorycap_test.go` and `internal/testcover/runner_test.go`) → G1 and G4b, fixing a test that assumed the local environment. Reporting the stderr is a diagnostic aid for the same failure, so it traces to G1.
- C3, gaterun's cancel kills the process group when no tied handle exists yet (`internal/gaterun/child.go:79-86`) → G1, the gaterun test. It is production code, but the Goal lists this failure, so it is not unrequested scope.
- No change traces to no decision. No commit carries a `Pattern-Departure:` trailer.

**Findings**

- **F1 — MEDIUM, `decision`, `_lym/landing/summary.md` "Test results on the farm".** G4d's proof is incomplete: the after runs still fail gitkit's rundir test and tmuxkit's `TestSetEnv` in tier0, tier1 and tier2.
  - Evidence: the summary's table shows tier0 "2 (same)", tier1 "3 (gitkit rundir; tmuxkit `TestSetEnv`)" and tier2 "2 (tmuxkit `TestSetEnv`)". The summary explains that the farm still ran the base `lymfarm`.
  - The Goal asks for "the same whole runs on the farm, every failure gone".
  - The diff cannot close this gap. It needs a rerun on a farm serving this build, or a ruling from the parent, so the fixer should leave the code in place and defer to the parent.
- **F2 — LOW, `decision`, `_lym/landing/summary.md` "Skips on the farm that a local run does not have".** The 10 "dotnet is not on PATH" skips are a difference the farm can remove.
  - The summary defers them as "separate work". The Goal's Idea keeps a skip only for "a difference the farm cannot remove", and the Aim is "everything runs on the farm and passes there".
  - The skip names its cause, so nothing passes silently. The open question is only whether .NET on the farm is this task's work or a board note for a new task, which is the parent's to rule.

No tool calls made. No throwaway repositories created.
