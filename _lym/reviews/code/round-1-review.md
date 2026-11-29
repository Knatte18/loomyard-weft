---
verdict: APPROVED
---

The diff adds `boardkit.InstallReplay(t)` to `TestBattenIntegration_GoneTaskWorktree/ALandedPairIsRestoredFromItsArchiveTagAndReadopted` (`internal/battencli/readopt_integration_test.go:199`).
That is what the board entry's `## What to do` asks for, and the parent's added entry rules that no production code changes.
No lens and no holistic check found a defect.

## Evidence the handler gathered

- The subtest run alone at tier 1 on HEAD passed (`lym gate test --wait --tier 1 ./internal/battencli -- -run '...ALandedPairIsRestoredFromItsArchiveTagAndReadopted$'`).
- The package run at tier 1 with every test that calls `boardkit.InstallReplay` skipped passed with no failure.
  The skipped tests were the five `TestCancelIntegration_*` tests, `TestResolveBattenPrime`, `TestVerbs_RunFromABeam`, `TestBeamLanding_ReachesWorktreeCreateSkip`, `TestWorktreeCreate_ForksFromTheBeam` and the two replay subtests of `TestBattenIntegration_GoneTaskWorktree`.
  That run covers the table-driven rows and the other subtests of `TestBattenIntegration_GoneTaskWorktree`.
  It also covers `deploy_integration_test.go`, the package's only file with a build tag (`!windows`), on this Linux host.
  So no other test in the package reaches a replay without registering one.
- No production code registers a replayer at init: the only registrations are `cmd/lym/main.go`'s pre-run and `boardkit.InstallReplay`.
  No battencli test asserts `ErrReplayerMissing`.
  So registering earlier in a filtered run changes no sibling's result.

## Focus entries

- Sweep of the other tests: settled by the skip run above; no omission remains.
- Coverage of the added registration: it runs before every `ownerPreflight` call and every hub step the subtest makes.
  Its once-only process-wide effect is the one `ARemovedPairBeforeLandFailsTheRunNamingTheCancel` already has, and siblings pass both with it and without it.
- Summary and commit claims: the sweep claim, the precedent sibling and the "matching the package's other tests" design note all match the code.
  The claim that the subtest failed every time when run alone on base was not re-run, because the review is read-only and checks out no base tree.
  It holds from the code: with no ledger registered, `runLedger` returns `ErrReplayerMissing` on every call (`internal/fabricengine/boltreplay.go:115-121`).
  The `Root-Cause:` trailer names the missing call, which is the defect the line removes.
- Merge danger: `two-way` fits a one-line change to a test file, which touches no record format, no config meaning, no data and nothing pushed outward.
  `battencli` names the one package the diff can break.
  Neither the summary nor the commit message names the tooling that wrote the change.
  "Bolt" and its replayer are subjects of the repository's own code.

## Rejected

- None; no lens raised a finding.
