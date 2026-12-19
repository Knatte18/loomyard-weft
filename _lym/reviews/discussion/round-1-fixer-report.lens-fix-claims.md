```yaml
lens: fix-claims
outcome: reported
```

Task: the fix-claims check. I tested each factual sentence the fix added or rewrote in the decision record against the code at HEAD.

no findings

Claims checked and confirmed:
- **Resume refusal:** `ResumeStepOf` and `NoLiveDriverRefusal` decide it (`internal/loomcore/driverstrand.go:42,66`).
- **Bootstrap refusal kind:** `stepKindForBootstrapStage` is pure and maps onto `shedverbs` kinds (`internal/loomcli/step.go:15`). Its table `TestStepKindForBootstrapStage` is `tier0` (`step_test.go:60-61`).
- **Ahead-Await wiring:** `aheadwiring.go` calls `StuckCount`, `LandingsOf`, `StandDependencies`, `PlannedCandidate` and `RetriesDeferredWrite` (lines 61, 76, 288, 310, 167).
- **Landing seams:** `loomcli` calls `ClassifyUpstreamRead`, `StepAfterRecordCommit` and `OutcomeOfRecordPush` (`internal/loomcli/landingdeps.go:415,610,623`).
- **Parent-push settle rules:** `settleLandings`, `settleOnOrigin` and `decideParentPush` exist in `internal/runpusher/parent.go`.
- **Notice stamp:** `NotifyParentHalt` applies `WithRunAutonomy` (`internal/orchcli/notify.go:91-92`). Both stamped `loomcli` seams go through it (`prepush.go:207`, `drivewiring.go:207`). `ParentNoticeLine` prefixes the slug (`runnotices.go:66`) and is used at `wiring.go:960`.
- **First-seed-only pins:** the `seedErr == nil` guard is shared by the run-usage write, the pin write and the friction-directory clear (`sharedbootstrap.go:170,175,362`). `seedErr` is `loomshed.Seed`'s answer (line 149).
- **Pins step through `lym loom step`:** step re-enters `seedAndCommitBootstrap` (`arm.go:720`), so the new step can run as written.
- **`EncloseAt`:** it wraps the git failure with `%w` outside `ErrQuarryUnavailable`, then wraps a quarry error, then a length mismatch, in `ErrQuarryUnavailable` (`repo.go:204-213`).
- **`burlerengine` precedence:** it matches the switch order and the fork-audit-before-gate order in `review.go:275-317` and `fix.go:350-392`.
- **D6 tool facts:** `--no-carry` is in `lym gate test --help`. `package_costs` and `--slug` are described in `lym gate report --help`. The `latest` entry carries `host`, `measured` and `processes`. `-count=1` and the test-cache rule are in `internal/gatecli/doc.go`, and `observeBudget` leaves a cached package unmeasured.

Tool calls:
1. Grepped `loomcli` for its calls of the `landingreads.go` rows and `ParentNoticeLine`, and read `ParentNoticeLine`, `arm.go:700-725` and the head of `step_test.go`. My context did not show where `loomcli` calls those rows, how step reaches the bootstrap, or the tier of the step table.
2. Grepped `loomcli` for the autonomy-stamping `orchcli` notifiers. My context did not show the pre-push seam's notify path.

I created no throwaway repository.
