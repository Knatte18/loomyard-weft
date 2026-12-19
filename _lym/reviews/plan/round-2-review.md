---
verdict: BLOCKING
findings:
  - id: F15
    severity: BLOCKING
    class: design
    location: _lym/plan/02-landingcore-finalize-steps.md#Intent
    summary: "Card 2 has the stdlib-only internal/landingcore declare the HaltKind string values a second time (the core's names are the HaltKind constants' values), a repeated literal PATTERN-code-conventions forbids. The same gap runs through the moved texts of cards 2, 4, 5 and 6: reason prefixes, config and beam key names (keyName, gateKeyName, beamPullRequestName, the beamsetting keys) and configengine.AbsentValue are all out of the core's reach, and no card says how they arrive, so keeping the words character for character means writing them as literals, which PATTERN-config-key-names also forbids for key names."
    fix: "Two text edits. (1) In _lym/plan/00-overview.md, decision staged facts for every moved rule, add to the Decision bullet: A moved rule declares no name another package owns. Halt kind names, reason prefixes, the producer name and resume step, config and beam key names, other packages' constants such as configengine.AbsentValue, boardengine.RootSubject and the beamsetting keys, and path lists rendered under a cap are fields of its facts, which the caller fills from the declaring constant or helper (string(HaltX), LandingStopPrefix, OwnerHaltPrefix, keyName, gateKeyName, beamPullRequestName, dirtyPathList, gotoResumeStep); a row hands its own literal in. (2) In card 2's Stop bullet, replace the words and the core's names are the HaltKind constants' values with and the caller hands each name in as a fact, string(HaltX), so the core declares none."
  - id: F16
    severity: MEDIUM
    class: design
    location: _lym/plan/23-gitrepo-cut.md#Intent
    carries: F9
    summary: "Card 23 step 3 has the three kept push tests change their builder calls, but 7fb00112a rewrites one of those very lines: internal/gitrepo/ownbranch_integration_test.go:292, clone, _ := cloneFromBare(...) becomes clone, cloneRepo := cloneFromBare(...), and its new steps use cloneRepo. Finalize's merge-in therefore conflicts there, and the commit's side calls a cloneFromBare the card deleted."
    fix: "In card 23 step 3, replace the sentence on the three tests step 1 keeps with: for newBareRemote, newRepoWithRemote and cloneFromBare, move each body into broadrig_test.go (package gitrepo) under an exported name with the same parameters and results, taking testing.TB, and bind the old name to it in push_test.go as a package variable, such as var cloneFromBare = gitrepo.CloneFromBare, so the call lines of TestPush and TestOwnBranchPlumbing stay byte for byte. In the overview decision the push tracking writes of 7fb00112a, replace only their builder calls move onto the rig with the builders they call move onto the rig and keep their old names as bindings. Unverified: the merge of 7fb00112a over the result was not run."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: open
    answer: "The commit leaves the builders' definitions alone, but it changes a call of one of them (ownbranch_integration_test.go:292), which card 23 tells the implementer to change too."
  - id: F10
    status: resolved
    answer: "Settled by the added entry Added after Discussion (parent, 2026-12-19): F10: per-file accounting at run time."
  - id: F11
    status: resolved
    answer: "Settled by the added entry Added after Discussion (parent, 2026-12-19): F11: no second redundancy run; the re-run is gone from the overview and cards 20 to 23."
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [BLOCKING] The core cannot reach the names its moved texts carry

**Location:** `_lym/plan/02-landingcore-finalize-steps.md`, Intent, the `Stop` and `StopKind` bullet.

**Issue:** `HaltKind`'s values are declared in `internal/landingshed/handback.go`,
and card 2 neither lists those constants as targets nor redeclares them from the core.
The moved texts also call `keyName(squashKey)` (`finalize_pr.go`, `mergeRefusalReason`),
`gateKeyName("build.timeout_min")` (`verifygate.go`, `verdict`), and read the `beamsetting` keys
and `configengine.AbsentValue` (`finalize.go`, `configChangeNotice`).
The core imports the standard library alone.

The quoted sentence lies next to this round's changed `stopEnding` bullet, not inside it.
The incremental round's changed-hunk rule conflicts here with the instruction
that every listed-constraint violation is a BLOCKING finding, and the constraint wins.

### [MEDIUM] Card 23 still edits a line 7fb00112a rewrites

**Location:** `_lym/plan/23-gitrepo-cut.md`, Intent step 3.

**Issue:** `git show 7fb00112a -- internal/gitrepo/ownbranch_integration_test.go` shows the commit changing
the `cloneFromBare` call in `TestOwnBranchPlumbing` and using the returned repository in new steps.
The branch does not hold that commit, so the two edits of one line meet at Finalize.

## Focus verdicts

- Cards 2 to 7: a `Stop` reaches `halt`, `stuck`, `fail` and `landingHalt` through the new `stopEnding`.
  No `Stop` reaches `lockEnding` or `gateEnding`, whose callers keep passing `(reason, err)`.
  None of the six helpers is re-signed, so card 2's `ImpactSummary` matches.
  Checked by reading signatures and callers, not by compiling.
- Cards 8, 14, 16, 18: each flow now has its own `tier1` file in the external test package and an untagged rig,
  which fits `PATTERN-test-speed`.
  Card 18 leaves retry to `pushretry_integration_test.go`, which reaches `pushSleep` and `pushMaxAttempts`.
  Card 8's flow needs one seam value its card omits (below).
- Cards 13 and 20 to 23: card 22's `anchorFake` rewrite and card 20's kept lock store hold.
  `TestRemoveVerdict`'s planned rows cover `remover.run`'s choices.
  The gaps found are under Rejected.
- Cards 17 and 23: card 17's byte-for-byte instruction for `moveTrackingRef` holds; card 23 does not (F16).
- Card 12: `internal/fabricengine`'s tests hold 64 builder call sites by the rule in `scankit`'s `callSites`,
  counted by grep, so a cap no higher than 65 holds.
  The cap test prints a count only when it fails.

## Rejected

These are real by my reading and are not findings only because this round admits a new finding
solely at BLOCKING on a changed hunk.
The first two would be BLOCKING in a full round.

- Not raised, outside the changed hunks (BLOCKING): no card moves several choices `Finalize` decides inline over reads
  and tests prove through stand-ins, as D2 asks.
  They are `autorunStop` and `strayLymStop` (`autorun_test.go`), `parentMergeTip` (`TestParentMergeTip`),
  and `keepTaskTip`, `settleLanding` and `ownCommitToSettle` (`finalize_landingrecord_test.go`).
  No card file names any of them.
  Card 20 then has to keep those tests and their stand-ins, or delete rules nothing else holds.
- Not raised, outside the changed hunks (BLOCKING): card 21 step 3 deletes every `fakeSubstrates` test bar two.
  `TestEndBeforeSessionDown` is the one test of `lym reed down`'s refusal of a running run and of sparing the dobby,
  and `TestRemovePair_ClearStray` the one test of when a stray directory is deleted.
  Card 15 moves no `EndBeforeSessionDown` choice beyond `settledForSessionDown`, and card 16's flow has neither step (D7).
- Not raised (MEDIUM): card 8's `newLandingDeps` sets no `MergeRecordPath`.
  `mergeParent` always calls `WriteMergeRecord` with it, and a rename to an empty path fails,
  so the flow cannot reach `Done` as written.
- Not raised (MEDIUM): card 2's `ParentSync` and `ReconcileStop` return only a `Stop`,
  which cannot ask for the fast-forward, the owed read or the lazy `RemoveFollowUp` read,
  against the overview's staged-facts decision.
- Not raised (MEDIUM): card 15's `nextRunReadStep` returns a step alone,
  so no pure function holds how `runReader.read` fills records and inputs, which `TestReadRun` proves
  and card 21 deletes.
- Not raised (MEDIUM): `TestRemover` alone checks that `remover.run` takes the pause exemption first and restores it.
  Card 22 deletes it, and card 14's flow sets no pause.
- Not raised (LOW): card 4 places `coversGate` in `failedTestsRun`;
  it is computed in `failedTestsProbe`, which is not among the card's targets.
- Not raised (LOW): card 22 step 2 names neither a deleted nor a kept side for the batten-live rows of `TestChangeAnchor`,
  whose check card 13 leaves in the CLI.

## Focus departures

- Directive: "for each test a card deletes, empties or narrows, read the test file whole and settle whether
  the named destination holds every check and row".
  Cards 20 to 23 name no per-test destination, since the F10 entry settles that accounting at run time.
  I read the files where a card names a destination or a stand-in question arose,
  not every file those cards may delete from;
  most `internal/landingshed` and `internal/gitrepo` test files were searched or left unread.
