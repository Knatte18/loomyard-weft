---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The summary's Merge danger section now reads one-way and gate."
  - id: F2
    status: resolved
    answer: "The ABuildThatCrashesTwiceFailsOnTheRerun row runs kill -ABRT $$, so the shell dies of the signal; exitCodeOf reads that as 1, which would fail the row on wantRuns, wantExit and wantAnnounced. The row passes on this tree."
  - id: F3
    status: resolved
    answer: The idle-host bullet now bounds the package's time by the call's 44.6s wall time and no longer leans on a missing notice.
  - id: F4
    status: resolved
    answer: "rerunCrashedBuild prints the could-not-start line to stderr beside the logger.Warn."
  - id: F5
    status: resolved
    answer: "budgetRerun reads busyBefore only when result.record.Host is empty."
  - id: F6
    status: resolved
    answer: The RunnerCrash and Rerun docs in runlog.go now cover the shared build.
  - id: F7
    status: resolved
    answer: docs/dotnet-hub.md states the crashed build's rerun after the --no-build pair.
  - id: F8
    status: resolved
    answer: The TierExitCode doc names tier or build commands and a test runner or toolchain.
  - id: F9
    status: resolved
    answer: "doc.go holds the two restored follow-up sentences again, at lines 583 and 584."
---

No new BLOCKING defect on a changed hunk, and every prior finding is resolved.

I ran `lym gate test --tier 0 ./internal/gatecli -- -run '^(TestRunBuild|TestBudgetJudgment|TestHostBusyShare)$' -count=1` on this tree: 28 passed, 0 failed.

## Focus answers

- **`TestRunBuild` and a build shell killed by a crash signal.**
  The `ABuildThatCrashesTwiceFailsOnTheRerun` row runs `echo run >> runs; kill -ABRT $$`, so the shell dies of SIGABRT.
  `gaterun.TierExitCode` reads that as 134 and the build reruns.
  `exitCodeOf` in `run.go` returns 1 for any wait error whose `ExitCode()` is negative.
  Put back, it would end the build after one run with exit 1 and no announcement,
  so the row's `wantRuns: 2`, `wantExit: abort` and `wantAnnounced` checks would each fail.
  Removing the rerun fails the same row and `ACrashedBuildWhoseRerunPassesLetsItsTierRun`. Not a defect.
- **`rerunCrashedBuild` when the rerun cannot start.**
  stderr shows the announcement, then `gate test: the rerun of the build before <tier> could not start, so its crash stands: <refusal>`.
  `runBuild` then fails the build on the first attempt's crash exit, with the first attempt's record and log path.
  The refusal text itself opens `gate test:`, so the line repeats that prefix; it is cosmetic and below this round's BLOCKING bar.
  When the call ends during the delay, the announcement stands alone, and the cancellation reports the call's end. Not a defect.
- **`budgetRerun`'s load reads.**
  The before-read runs only when the first run's record has no host, which means this machine.
  The after-read runs only when the re-run's record has no host, which covers a local re-run and a farm re-run that fell back here.
  A farm re-run reads nothing.
  A void or refused re-run returns before the after-read.
  One read is spent without being used: the after-read also runs when every re-run time came in within the budget, about a second per such re-run.
  It is an efficiency point, not a wrong verdict, and below this round's bar.
- **`_lym/landing/summary.md`.**
  Door `one-way` and blast radius `gate` cover the new notice kind and field, the build's extra record and the build's exit-code change.
  The idle-host figures come from a `--host local --tier 1 ./internal/gatecli -- -count=1` call logged at 08:29:40 on 2026-12-08, after `eaed14891` and before the round-1 fix commits.
  Those later commits change gatecli's tests only by removing probe windows (`62f5e6bdb`, `476e7a176`) and changing one test row's command,
  so the 44.6s bound still holds for HEAD.
  The bullet cites a test count of 1248, which shows the call reached the package's tests.

## Rejected

- The summary says `judgeBudget` takes the larger of the shares read, but `budgetRerun` takes the max and `judgeBudget` compares it. The behaviour it describes is right. This is a LOW wording point, and the incremental round raises only BLOCKING findings.
- The red-first request in `redfirst.go` sets no `hostLoad`. Its budget is off, because `request.checkoutRoot` turns the policy off, so the probe is never read there.
- `farmroute_integration_linux_test.go` builds its `testRequest` without a probe, so its local-re-run budget finding does not depend on the host's load.
