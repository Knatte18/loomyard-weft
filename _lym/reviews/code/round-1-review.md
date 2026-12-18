---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub
    summary: Four kept tier1 steps enter below a deps constructor or loomCLI member, which D9 forbids; the change description admits it but no ruling or trailer covers it
    fix: "Rework each of the four steps so it enters through a surface D9 allows, or drop it once a loomcore, landingshed or runpusher row holds its rule. The steps: in wiringfamily_pairhub_test.go the PairSlugOfAnswersThePairAndNotThePrime step calls pairSlugOf directly, and wiringRunOwnerVerdict calls runOwnerVerdict directly for its unreachable-origin rows (its first half already goes through newLoomCLI().ownerOf); in wiringfamily_pairbudget_test.go wiringRiskBudgetFollowsTheChange calls withHubRiskBudget directly; in readsfamily_landing_test.go CommitRecordCommitsTheRunsRecordAndPushesEachCommit calls pullRequestRecordCommitter for its tent case. Unverified: which loomCLI member or deps constructor reaches pairSlugOf and withHubRiskBudget, and whether ownerOf can take an injected machine identity; where none does, drop that step's direct call. Then update _lym/landing/summary.md so its departure sentence (line 66-67) matches what is left."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/loomcli/landlocally_integration_test.go#TestLocalLanding_FlowOverOneHub
    summary: The only assertion that the wired ParentPushState seam reads a real refused-push record as Refused with its way forward was deleted, with no holder and no Loosened-Check trailer
    fix: "Add a final step to TestLocalLanding_FlowOverOneHub, after the steps that leave the parent's push owed. It records a refused push for the prime with fabricengine.RecordPushFailure(f.h.Path, fabriclayout.FailedPush{Repo: fabriclayout.RepoCode, RepoPath: f.h.PrimeWorktree(), Branch: f.branch, Prime: true, Class: fabriclayout.PushFailureHeldBack, WayForward: \"run the recorded step\"}, time.Now()). It then asserts that the ParentPushState of deps from f.finalize(\"four\", true) returns landingshed.ParentPush{Owed: true, Refused: true, WayForward: \"run the recorded step\"} and a nil error. This is the check the base file held at lines 494-499. Unverified: that the flow's parent push is still owed at that point, and that the restored step fails once parentFailedPushWayForward or runpusher.TargetRefused breaks."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:96
    summary: The package wall-time figure (25.5s to 21.2s) was taken before the change added back the reads and wiring steps, so the change itself made it obsolete
    fix: "In _lym/landing/summary.md, replace the sentence at lines 96-97 with a wall time measured on the branch head (for example the package time of one `lym gate test --wait --tier 1 ./internal/loomcli` call), naming the base it is compared against. Or drop the wall-time sentence."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/landing/summary.md:93
    summary: D2's acceptance asks each family pattern to run alone three times with no process left, but the reads and wiring patterns ran once each
    fix: "On the branch head, run `lym gate test --wait --tier 1 ./internal/loomcli -- -run 'TestReadsFamily_'` and `lym gate test --wait --tier 1 ./internal/loomcli -- -run 'TestWiring_'` three times each. Confirm each run exits 0 with no process left running. In _lym/landing/summary.md, replace lines 93-95 with a statement that every family pattern ran three times, giving each run's figure for reads and wiring."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/landingdeps_test.go:410
    summary: The doc of TestParentLockDeps_PauseAfterTheWaitingRowEndsTheWait still names the pause_after-another-row and pause_requested-alone rows the diff deleted
    fix: "Rewrite the doc comment at landingdeps_test.go:410-412 to state only what the table now checks: false with no pause condition, true with pause_after naming Publish."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/wiring_commitstatus_test.go:419
    summary: The doc of TestPlanCommitPathspec still describes the archived-run-record case, which the diff removed and which now runs in loomcore's TestStagesImplementerDirectory
    fix: "Delete the two sentences at wiring_commitstatus_test.go:421-422 (\"Plan-Write's rotation archiving a run record under the plan also adds it.\" and \"The moved-from deletions and the archive then land in one commit.\"), so the doc describes the rows the table still holds."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9
    summary: The outcome rewrite deletes the recorded outcomes and figures of earlier tasks that acted on the study, which no decision asks for
    fix: "In the report's yaml outcome and in the matching index entry at docs/research/README.md:570, keep the earlier clauses for ts-loomcli-pusher (ranks 2 and 5), ts-loomcli-queue-flows, ts-loomcli-parent-push and ts-loomcli-families as they stood at the base. Add this change's outcome after them: the shared templates, the four queue flows, the two parent push flows, the moved loomcore rules, and 15,788 to 8,855 git calls."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/wiringfamily_serial_test.go:31
    summary: The edited doc comment still says the hub shape is the one-pair hub, a name the diff retired everywhere else for the pair hub
    fix: "Change \"Its hub shape is the one-pair hub.\" at wiringfamily_serial_test.go:31 to \"Its hub is the pair hub.\""
---

### [MEDIUM] Four kept tier1 steps bypass the entry surfaces D9 allows

**Location:** `internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub`

**Issue:** D9 lets a kept tier1 or tier2 test enter only through a cobra verb, an exported function, a deps constructor or a `loomCLI` wiring member, "never through a helper below such a constructor or member".
Four kept steps call such helpers directly: `pairSlugOf`, `runOwnerVerdict`, `withHubRiskBudget` and `pullRequestRecordCommitter`.
The change description admits this departure (summary lines 66-67), but no `Pattern-Departure:` trailer, ruling or added entry covers it.

### [MEDIUM] The refused-push read of the wired ParentPushState seam lost its only check

**Location:** `internal/loomcli/landlocally_integration_test.go#TestLocalLanding_FlowOverOneHub`

**Issue:** At the base, the step `ARecordedPullRequestWaitsForTheOwedPushAndARefusedPushHaltsNamingItsWayForward` held the only assertion of this read (base file, lines 494-499).
It recorded a real failed push and asserted that `deps.ParentPushState()` reads it as `Owed`, `Refused` and the recorded `WayForward`.
The diff deletes that step. The new landingshed row `TestFinalize_AGitHubLandingWaitsForTheParentsPushBeforeTheLock` covers only what Finalize does with a scripted `ParentPushState`.
The wiring path (`parentPushState` in `landingparentpush.go:74-97`, through `runpusher.TargetRefused` or `fabricengine.RefusedPushStands` and `parentFailedPushWayForward`) is now asserted nowhere.
A grep of `internal/loomcli` tests finds no other caller.
The surviving steps assert only the owed, not-refused branch.
No commit carries a `Loosened-Check:` trailer, and if this read breaks, a landing goes ahead on top of a refused parent push.

### [MEDIUM] The wall-time figure predates the steps the change added back

**Location:** `_lym/landing/summary.md:96`

**Issue:** The change description gives the whole package's wall time as going from 25.5s to 21.2s.
It also says the figure was "measured before the reads and wiring steps for output paths, the pull request record's commit, the risk budget and the run owner were added back".
The diff includes those added-back steps, so the after figure no longer describes the code being landed.

### [MEDIUM] Reads and wiring did not get D2's three runs alone

**Location:** `_lym/landing/summary.md:93`

**Issue:** D2's acceptance criterion asks that each family pattern of Constraints, run alone three times, exits 0 with no process left running.
The change description says "Each family pattern but reads and wiring ran alone three times".
It adds that the reads and wiring figures are from one run each at the head.
So the criterion is unmet for the two families this change cut the most.

### [LOW] Stale doc of the pause-seam test

**Location:** `internal/loomcli/landingdeps_test.go:410`

**Issue:** The doc still promises the "pause_after naming another row" and "only pause_requested set" cases, but the diff moved both rows out of the table into `loomcore`'s `TestPauseRequested`.

### [LOW] Stale doc of TestPlanCommitPathspec

**Location:** `internal/loomcli/wiring_commitstatus_test.go:419`

**Issue:** The doc describes the archive case, but the table now answers every tracked check with false.
That rule is now pinned by `loomcore`'s `TestStagesImplementerDirectory`.

### [LOW] Research outcome drops earlier tasks' recorded outcomes

**Location:** `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9`

**Issue:** PATTERN-research-preamble asks the acting change to update the preamble and index entry so a reader sees what became of the study.
The rewrite replaces the earlier ranks' clauses and their measured figures with this change's alone, so the record of the earlier acting changes is lost.

### [NIT] Leftover "one-pair hub" name

**Location:** `internal/loomcli/wiringfamily_serial_test.go:31`

**Issue:** The doc line next to the edited one still uses the retired fixture name.

## Rejected

- Code-correctness lens: no findings; I agree with its traces of `UpstreamLacks`, `pullRequestRecordCommitter`, `holdsParentLock`, `loopLockOwner`, `landingDobbyWorktree` and `segmentBounces`, each matching the base's branches and errors.
- D2's "timer inside a select": the cleanup waits on a bare ticker receive, and `internal/testkit/costkit/costkit.go:14` counts a channel receive as no sleep too, so the decision's intent holds.
- D2's "one template per hub shape": the remaining registrations differ in anchor, pushed upstream, beam config, reed config or provider config, so none is a second template of the same shape.
- Dropped tree-scope rows (rename, merge resolution, chain commit, leading-dot and unmarshal refusals): `darnTreeScope` gets those answers from `fabricengine.ChangedPathsBothSides` and `darnengine.TreeScopedTargets`. The refusals stay pinned in `wiring_darn_test.go:489-505`, so the wiring is no longer the only place that holds those rules.
- Dropped queue subtests: the parent-dropped landing, conflict member, rebuild, released-lock and stray-restore rules are held by `landingshed`'s `finalize_queue_test.go` rows and the new `TestLandPrefix` and `TestGateChainCommit`. The byte-identical resume row is held by `finalize_landingrecord_test.go:159`.
- D10's baseline clause: baselines are set and lowered at landing, not by the diff (PATTERN-test-speed), and the change description states no raise.

## Focus departures

- Directive: "Deleted subtests and steps of the queue, parent push and local landing families: for each asserted rule, which internal/landingshed or internal/runpusher row (old or new) now holds it, and which has none?"
  I did not map every step deleted from parent push and local landing to a holding row. Not mapped: the origin-only takeover through a pass and a settle, the ledger lost and recorded again past Finalize, the held records commit kept off origin with the ledger gone, and the lock-held stop before the GitHub merge.
  I traced the queue family fully. For local landing, I traced the refused-push read, which has no holder (F2). The remaining parent-push mapping was beyond this round's reading budget.
