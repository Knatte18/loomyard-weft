---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: TestGateRedFirst_Dotnet now reads gateslot.FindRunnerCrash over the verb's output beside the envelope's crash wording, so a dotnet test run that crashes in its run and rerun after a good build fails with the crash message, not the wrong-verdict one.
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: _lym/landing/summary.md now says the crash was seen once, did not repeat, and its cause was not established. The first commit's message keeps its host-runtime claim, which no commit can now change.
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/gatecli/build.go#runBuild
    summary: The diff still carries the shared build's crash rerun that the arbiter's ruling on round-1 F2 orders reverted, with its docs, its test step and a change description that describes it
    fix: "Apply the ruling as written. In internal/gatecli/build.go put runBuild back to main's single run: drop runBuildOnce, buildAttempt, the rerun branch, `Rerun: preface != nil`, the preface log buffer, and the switch from exitCodeOf (still defined in internal/gatecli/run.go) to gaterun.TierExitCode; restore the file header and runBuild's doc to main's text. Keep crashSignalOf and its syscall import, since noTestRanReason in redfirstdotnet.go and runnerCrash in tierrun.go call it. Drop the added rerun lines in internal/gatecli/doc.go (restore `The build step is not rerun.` and the single-run slot bound), cli.go (the defaultRerunDelay line and both rerunDelay lines), run.go (the second buildDone line), internal/gateslot/config.go, runlog.go, template.yaml (both the shared_build and build keys), tiers.go (restore `runs once for all`), docs/dotnet-hub.md, docs/overview.md and pattern/PATTERN-gate-slot.md. In internal/gatecli/test_integration_test.go drop helperBuildCrashOnceEnv, helperBuildCrashLine, the crash-once branch in runStandIn and the subtest `a build that crashes runs once more and the tiers that opt in run after its pass`. In internal/gatecli/redfirstdotnet_integration_test.go keep the crash check but reword its Fatalf, since a single crashed build is no longer rerun: say the host's dotnet crashed in the build, or in the test run and its rerun, which is no red-first verdict. Keep the red-first crash wording, its row in redfirstdotnet_test.go and the tierrun.go ratchet entry at 1064 while tierrun.go stays a line shorter. Rewrite _lym/landing/summary.md to describe only what remains: the red-first reason naming the crash signal, crashSignalOf, the integration test's crash check, and the ratchet entry; drop the rerun's What-changes bullet, the first two Design decisions bullets and the rerun's Tests bullet. Unverified: that TestGateRedFirst_Dotnet's crash check still fails once noTestRanReason's crash wording is broken, since no run can force a real CLR crash."
---

### [MEDIUM] The ruled revert of the shared build's crash rerun is not applied

**Location:** `internal/gatecli/build.go#runBuild`

**Issue:** The decision record's `## Rulings` holds the arbiter's ruling on round-1 F2: revert runBuild to main's single run and drop every line the rerun added in doc.go, cli.go, run.go, the gateslot files, the two docs, the pattern background and the integration test's crash-once step, keeping only crashSignalOf, the red-first crash wording, its unit row, the integration test's crash check and the ratchet entry.
The parent ruled F2 in scope as fixer work.
None of the round's commits reverts anything:
runBuild still splits into runBuildOnce and buildAttempt, still reruns after a crash signal and marks the record `Rerun`,
and the round-2 commits (458609f56 through 58d731b9c) add more documentation of the rerun to template.yaml, cli.go and run.go.
`_lym/landing/summary.md` still opens with "Run a crashed shared build once more" and describes the rerun as the change.
Once the rerun goes, the integration test's Fatalf text "crashed in the build or the test run and in its rerun" no longer holds for the build, which then gets no rerun.

Focus verdicts this round:

- TestGateRedFirst_Dotnet tells a crashed toolchain from a wrong verdict in both cases the focus names.
  A shared build that crashes twice blocks the tier with exit 134, so noTestRanReason puts "as its toolchain crashed" in the envelope.
  A dotnet test run that crashes in its run and rerun after a good build leaves judgeDotnetRedFirst unjudged with noTestRan false, redFirstVerdictExit returns non-zero, and the call's closing gateslot.RunnerCrashLine reaches the verb's output, which FindRunnerCrash finds.
  Not a defect, bar the message wording the revert makes stale.
- The summary's cause claims now rest on what the branch holds: one crash, not repeated, cause not established.
  Commit cc4fcbb15's message still asserts "the crash is the host runtime's" with no evidence on the branch, but commit messages cannot be amended here, and in an incremental round this is no new BLOCKING finding.
- The rerun's descriptions in template.yaml (shared_build and build), cli.go's rerunDelay docs and run.go's buildDone doc match the code: one rerun on this machine after a crash signal, none after a timeout or cancel, buildDone cleared when the rerun's shell could not start.
  All of them are lines the ruling orders dropped.

## Rejected

- Judging the rerun's design on its merits: the arbiter's ruling settles that it leaves the run, so no finding is raised on its internals.
- Running the gatecli integration tiers: the open finding is a scope revert the code reading settles, and the verify gate owns build and test results.
