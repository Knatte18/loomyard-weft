```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the board entry's Goal points, which are the only decisions here: the decision record has no Added after Discussion entries.

**Decisions (board entry `## Goal`, `_lym/discussion/decision-record.md:17-20`)**
- G1: find whether the CLR crash is the host's `dotnet` failing under the test's load or environment, or something the red-first checkout hands it. Built by no diff change. Only the commit message and `_lym/landing/summary.md:5-7` carry the conclusion.
- G2: if the crash is the host's, the test tells a crashed toolchain apart from a wrong red-first verdict instead of failing as one. Built by C3 and C4.

**Changes**
- C1, the shared-build crash rerun: `runBuild`, `runBuildOnce`, `buildAttempt` and the `Rerun` mark in `internal/gatecli/build.go:44-139`. It traces to no decision: G2 asks the test to tell a crash apart, not for production gate behaviour to change. This is finding F1.
- C2, the `crashSignalOf` helper (`build.go:141-145`), `runnerCrash` calling it (`tierrun.go:668`), and the ratchet entry lowered from 1065 to 1064 (`cmd/lym/filelength_test.go:41`). Forced by C1 and C3 sharing the mapping; the ratchet entry is forced by PATTERN-file-length, since the file shrank.
- C3, `noTestRanReason` naming the crash signal (`redfirstdotnet.go:150-152`) and its row `ARunWhoseToolchainCrashedBeforeAnyTestRanNamesTheCrash` (`redfirstdotnet_test.go:193-196`). Traces to G2.
- C4, the `Fatalf` with a toolchain-crash message in `TestGateRedFirst_Dotnet` (`redfirstdotnet_integration_test.go:164-166`). Traces to G2.
- C5, the file header in `build.go:1` and the `doc.go:289-290` lines. Forced by C1.
- C6, the stand-in `helperBuildCrashOnceEnv` and the live-flow step "a build that crashes runs once more…" (`test_integration_test.go:76-80, 356-364, 1063-1087`). Forced by C1, as its test.

**Findings**

1. F1, MEDIUM, class `scope`, at `internal/gatecli/build.go:44-71`.
   - Summary: the diff adds a production rerun of every crashed shared build for every opted-in tier on every hub, which the Goal does not license. G2 asks only that the test tell a crashed toolchain apart from a wrong verdict, and C3 with C4 already does that.
   - Evidence: `decision-record.md:19-20`, against the rerun at `build.go:49-64`. `summary.md` "Design decisions" justifies the widening as the writer's own call, and no ruling or added entry backs it.
   - Fix: defer to the run's parent, who either rules the rerun in scope or files it as a board note for its own task. Reverting it would also drop C6 and the C5 lines that describe it.

2. F2, LOW, class `scope`, at `_lym/landing/summary.md:5-7`.
   - Summary: no change builds G1. Its verdict that the crash is the host's rests on two claims the branch cannot show: "the same test passed on the next run with no change" and "the same abort also shows up in ordinary .NET test runs on test farms". No log, run record or reproduction backs either.
   - Evidence: `summary.md:5-7` and the commit message body (`cc4fcbb15`, lines 2-3). G1 is at `decision-record.md:19`.
   - Fix: cite the run log or record path of the passing rerun and of a farm occurrence in the change description, or soften the conclusion to what the branch shows.

Tool calls: none; the inherited context held everything this lens needed.
Throwaway repositories created: none.
