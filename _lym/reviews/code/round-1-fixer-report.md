---
dispositions:
  - id: F1
    disposition: deferred
    reason: "A net shrink is not reached: fabric's test code still grows by a net 324 lines (398 at review), and getting below zero would need dropping tests the plan cards name as staying or core rows the acceptance criteria require. The duplicate tests and repeated setup that could go without that are cut; the figures and the blocking rows are in the deferred section."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, code round 1

Nine findings fixed; F1 is deferred after a partial cut.
Tier0 and tier1 over `internal/fabriccore`, `internal/fabricengine`, `internal/heddleengine` and `internal/shedengine`,
with every guard test, passed on the final tree (`e749c0cfb`).

## Changes

- **F2** (`bcaa43ec1`): a replay refused as dirty keeps its locks until `readWeftDirty` has read the paths;
  `runPull` releases anything still held once the rule returns.
- **F6** (`bcaa43ec1`): the warned-past records warning is logged before the code fetch.
- **F3** (`a47cd0b89`): new `fabriccore.OutcomeRefused`, mapped from any `*fabriccore.Refusal`, which `judgeRetry` ends on;
  the wrapper and the `BackoffSleep` swap are gone.
  The unverified fact holds: the only rule comparing against `OutcomeFailed` is `judgeRetry`.
- **F5** (`19697a38e`), **F9** (`7c5ac69cf`), **F10** (`3bd9bffdd`): as proposed.
- **F7** (`d938206a3`): as proposed; `TestBoltReplayOfHeddleEntries` is no longer parallel, since it captures the logger.
- **F8** (`8b3cbb12d`): as proposed; the scan reports nothing for the three added functions.
- **F4** (`6f27843b2`): the named reconcile, pull and hub-pull rows.
  The hub-pull row keeps a probed beam in the facts, so the row fails if the error stops ending the flow.
- **F1, partial** (`6f27843b2`): three duplicate Bolt pull cases deleted, the two fast-forward rows folded into one,
  and clone-commit-push setup replaced by `gitkit.CommitOnBare`.
  The commit message lists each deletion with what holds its rule, and carries two `Loosened-Check` trailers.
- **Self-check** (`0e50058ed`, `bfd50fe39`, `7cca7c9b4`): see below.
- **Gate repair** (`e749c0cfb`): `TestGofmt_ModuleFilesAreFormatted` failed on
  `internal/shedengine/replayfinalize_integration_test.go`, which the F3 commit left unformatted.
  The file is formatted now; only whitespace changed.

### Red checks

Each test was run with the code it covers broken, showed as failed, and passed again once the code was restored.

- `TestPushSide/RefusedRetryIsReturnedUnrecorded`: ended as a recorded `other` failure.
- `TestReplayRefusesAnUnsuppliedCodec/ARejectedBoltPushReturnsTheRefusalWithNoFailedPushRecord`:
  the push waited three times, mailed and recorded a failure.
- `TestOutcomeClassOf/RefusalAheadOfTakeover`: classed `takeover`.
- `TestReconcileSweepFlow`, each added `Verdict` row: wrong error or detail text.
- `TestPullFlow`, each added `Verdict_` row: wrong outcome.
- `TestBoltAndHubPullFlows/AnUnreadableBeamListEnds`: listed the beam's pull.
- `TestBoltReplayOfHeddleEntries`: the log lacked `entry=x` and `field=text`;
  with the replay skipped, upstream was not under HEAD.
- `TestBoltReplay_NamesNoBoardFile`: found the planted literal in each added reader.
- `TestBolt_PullThenCommitWritten`, the folded fast-forward case and the no-upstream case: `file_written` entries missing;
  the seed case: no `commits_dropped` entry.

## Self-check

- fix-consistency, MEDIUM, the module doc's error-to-class paragraph omitted the refused class: fixed.
- fix-consistency, LOW, `TestOutcomeClassOf` had no refusal row: fixed, one change with the affected-set item 3.
- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set, MEDIUM, reconcile verdict branches still without a row: fixed.
- fix-affected-set, LOW, pull `NamespaceErr` and `ProbeErr` had no verdict row: fixed.
- fix-affected-set, MEDIUM, no refusal row in the engine's class table: fixed.
- fix-affected-set, LOW, the pull flow's ended-set readers were missing from the board-name scan: fixed.

## Disputed

None.

## Deferred

### F1: fabric's test code still grows

Measured with `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` over the test files:

| Package | Added | Deleted | Net |
| --- | --- | --- | --- |
| `internal/fabricengine` | 502 | 1604 | -1102 |
| `internal/fabriccore` | 1358 | 0 | +1358 |
| `internal/fabriccli` | 68 | 0 | +68 |
| total | 1928 | 1604 | +324 |

What blocks the rest of the cut:

- The new `internal/fabriccore` tables hold each moved verb's refusals, verdicts, phase requests and action order,
  which the acceptance criteria require, and F4 and the self-check added rows to them.
- The `internal/fabriccli` lines test the required-seam installer.
- The plan cards name these engine tests as staying: `TestRecordsReplay`'s `Weft` group and its three Bolt subtests,
  the pull tests, the listed reconcile tests, the kept parent-tips and fast-forward cases, and the hub pull's stop tests.

Choices for the parent, neither taken here:

- Release some of the named engine tests.
  The clearest candidates are `TestRecordsReplay`'s `Weft` conflict and dirty subtests,
  which overlap `TestPull_WeftDivergedWarpAdvancesCleanly`'s conflict and dirty subtests.
  This alone does not reach a net shrink.
- Accept the growth for this part.

One further fold was left undone: a shared verdict-loop helper in `internal/fabriccore`,
estimated at about 50 lines, which changes no figure's sign.

## Rulings

None.
