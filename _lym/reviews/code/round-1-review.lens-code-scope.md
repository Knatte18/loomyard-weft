```yaml
lens: code-scope
outcome: reported
```

My lens is code-scope: I traced each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Per change → decision**
- **C1: `stepAutonomy` takes `dir` and `env`; the verb resolves cwd and passes nil env; the test drops `t.Chdir`/`t.Setenv` and runs parallel** (`autonomytoggle.go`, `autonomytoggle_integration_test.go`). Traces to the Aim's speed target, by removing serial tier1 time. The production signature change is forced by the test change, which needs it.
- **C2: `TestMain` unsets `agentname.StrandNameEnv`; three tests drop `t.Setenv` and run parallel** (`testmain_test.go`, `dobbyintake_integration_test.go`, `dobbynoticestamp_integration_test.go`). Traces to the Aim's speed target.
- **C3: the re-exec test drops its one-second sleep per poll** (`dobbyreexec_unix_integration_test.go`). Traces to the Aim's speed target.
- **C4: the two stale-hub-base tests use a plain `hubforge.CopyHub` in place of `landingHub`** (`dobbydeps_integration_test.go:846`, `:862`). Traces to the Aim's speed target. It builds a smaller rig per test, not a shared one, so it does not build "one shared rig".
- **C5: the before/after measurement table in `_lym/landing/summary.md`.** Traces to How point 4. It is not in the diff, but I checked it under this point.

**Per decision → changes**
- **Aim: speed tier1 up toward 10 s by a rewrite like fabricengine's.** C1–C4 build it partly. There is no rewrite, and the target is met in only one of the two final runs.
- **How 1: move the decisions into code that does no I/O and test them as table rows at tier0.** No change builds it.
- **How 2: few broad tests over one shared rig.** No change builds it.
- **How 3: keep every behaviour the old tests pinned covered.** C1–C4 claim to keep it; no assertion was removed. Coverage is the code-tests lens's to judge.
- **How 4: measure two runs before and after, and give both in the change description.** C5 builds it.
- **Measurement calls (orch grant).** A process permission, not code; nothing to trace.
- **Added after Discussion entries:** none in the record.

**Findings**

1. **BLOCKING, scope: How 2 ("few broad tests over one shared rig") is not built.**
   - Location: `internal/beamcli`, whole package; C4 at `dobbydeps_integration_test.go:846` and `:862`.
   - At HEAD the package still has 42 tier1 `tiergate.Require(t, 1)` calls in 16 files.
   - It makes 38 `hubforge.CopyHub`, 19 `hubforge.AddPairWith` and 16 `hubforge.AddPair` calls, each test building its own hub.
   - C4 replaces one per-test rig with another and adds a further `CopyHub` call; it does not consolidate.
   - The summary's "Design decisions" section does not mention this point.
   - Evidence: the record's `decision-record.md:17`, plus the grep counts above.

2. **MEDIUM, scope: How 1 (move I/O-free decisions to tier0 table rows) is not built.** It is waived by the writer's own claim, which no record entry backs.
   - Location: `internal/beamcli`.
   - `summary.md`, "Design decisions": "The tier0 layer was left as it is. Most of the package's decisions already sit behind seams that its 290 tier0 cases test as table rows."
   - "Most" concedes that some decisions are not behind such seams. The record has no Added-after-Discussion entry that waives this point.
   - Evidence: `decision-record.md:16`, `_lym/landing/summary.md` "Design decisions".

3. **MEDIUM, scope: the Aim (a rewrite like fabricengine's, tier1 target 10 s) is met only partly.**
   - Location: `internal/beamcli`.
   - The diff is four narrow test-speed tweaks.
   - The summary's own final figures are go test 5.5 s and 16.6 s (wall 9.3 s and 20.8 s). Only run 1 meets 10 s.
   - The report's beamcli row (`report.md:325`) ranks the package for a rewrite like fabricengine's. That rewrite reached 24 tests and 64 builder calls; the package still has 105 builder calls.
   - Evidence: `decision-record.md:6`, `:10-12`; `_lym/landing/summary.md` "Measurements"; `docs/research/speed/test-time-remeasure-2026-12-06/report.md:325`, `:332`.

**Rejected:** no change is unrequested scope. C1's change to the production signature is forced by its traced test change, and the production call keeps the old behaviour: it passes `lymcwd.Getwd()` and a nil env, so the child inherits the process environment.

**Tool calls**
1. Counted tier1 requires, hub-builder calls and rig helpers in `internal/beamcli`, and read the beamcli row of the remeasure report. My context lacked the package-wide counts at HEAD and the report's ranking.

I created no throwaway repositories.
