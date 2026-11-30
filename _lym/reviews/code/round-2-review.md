---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/fabriccore/pull_test.go
    summary: "Fabric's test code still grows by a net 324 lines (fabricengine tests +502/-1604, fabriccore tests +1358/-0, fabriccli tests +68/-0), while the added entry on test cuts and its acceptance criterion require this part to shrink it."
    fix: "Take one of two choices. (a) Cut until `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` over the test files of internal/fabricengine, internal/fabriccore and internal/fabriccli is net negative: fold the repeated verdict loops and snapshot builders in the new internal/fabriccore test files, delete rows that assert one branch twice, then delete internal/fabricengine tests whose rule a core row holds and that alone pin no engine read, error mapping, mutation entry or effect, including tests the plan cards name as staying where the added entry on test cuts outweighs the card. Keep a core row for every refusal, verdict, phase request and action order, and list each deletion with the row or test that holds its rule in the commit message. (b) Accept the gap: leave the covered rules as they are and report the measured figures and the tests that block the cut. Unverified: whether (a) can reach a net shrink without dropping a rule, and that each test left still fails once the code a deleted test covered is broken."
prior:
  - id: F1
    status: open
    answer: "The deferral reports the figures correctly, and the net is still positive. No added entry releases this part from the shrink the acceptance criteria ask."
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
    status: resolved
  - id: F10
    status: resolved
---

### [BLOCKING] Fabric's test code grows where the task requires it to shrink

**Location:** `internal/fabriccore/pull_test.go`

**Issue:** The added entry "The restructure cuts fabric's test code, it does not only move it" says review raises a part whose test code grows or barely shrinks, and the acceptance criteria ask that each part's fabric test code shrinks.
Measured over the review range, the test files of the three fabric packages add 1928 lines and delete 1604, a net of +324.
The round-1 cut removed duplicate Bolt pull cases and repeated setup, which did not change the sign.

## Rejected

Observations on the focus questions that are not findings.
The incremental round admits a new finding only at BLOCKING on a hunk the fixes changed.

- Dirty paths after a refused replay: `pullSteps.replay` keeps the push lock and the weft write lock on `ErrReplayDirty`, `readWeftDirty` reads the paths and then releases them, and `runPull` releases anything still held after `runRule` returns.
  This matches the locks the base's `settleUnmovedWeft` read under, and I found no path that leaves them held.
- Refused retry: `outcomeClassOf` classes any `*fabriccore.Refusal` as `OutcomeRefused`, and `judgeRetry` ends the push on it with no wait, no retry log line and no failed-push record.
  `TestPushSide/RefusedRetryIsReturnedUnrecorded`, `TestOutcomeClassOf/RefusalAheadOfTakeover` and `TestReplayRefusesAnUnsuppliedCodec/ARejectedBoltPushReturnsTheRefusalWithNoFailedPushRecord` hold it.
- Core tables: one verdict branch has no row.
  In `pullRecordsVerdict` (`internal/fabriccore/pull.go`), a weft only behind whose dirty read returns no path ends as `WeftWarned`; the `WarnedPast` row reaches the nothing-behind branch only.
  It is one branch outside what the round-1 finding on table coverage named.
- Test cuts against coverage: with the `ahead` row of `TestReadParentTips` gone, I found no engine test that pins the argument order of the `FieldParentTipAhead` read.
  With the arguments swapped, the kept diverged row would still pass, since both ancestry answers are false there.
  The removal predates the fixes.
- Test cuts against coverage: with `TestPullHub_HonorsSkipGitWithEverySideUpToDate` gone, I found no engine test of `runPullHub` handing `opts.SkipGit` to the flow.
  The plan names this deletion.
- Gate runs: tier0 and tier1 over `internal/fabriccore` and `internal/fabricengine`, and tier1 over `internal/shedengine`, `internal/boardengine`, `internal/heddleengine`, `internal/stencilsource` and `internal/fabriccli`, reported no failure.
