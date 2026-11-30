---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The test runs on the package's own gate fixture, not envkit.LandingDeps: envkit imports landingshed, so a package-internal landingshed test that imports it is an import cycle. It asserts what was proposed: a first pass sleeps, and a pass back from a fixer sleeps never."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed row that takes a folded entry's median to LastAt would pin the idle gaps F7 removes, since appendOrFold keeps the first call's StartedAt and moves only LastAt (internal/shedengine/run.go:747). The median row wants the first call's 2 minutes, and a TestTimeToFinalize row covers the LastAt branch through the time the run entered its current row. The other proposed rows are added, plus rows for the failed own-entry and queue reads the summary names."
  - id: F7
    disposition: fixed-differently
    reason: "A visit's length sums StartedAt to At per entry, not to LastAt: a folded entry's StartedAt to LastAt holds the halt-to-resume gaps between its folded calls (internal/shedengine/run.go:747), which are the gaps the finding is about. LastAt still sets the visit's end. The rest is as proposed."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (`internal/landingshed/finalize_gather.go`): `gatherBatch` reads the caller's own entry at every poll and ends the wait once it is gone or has an outcome.
- **F2**: `timeToFinalize` takes the window and reports no estimate for an overdue run; `runsDue` passes it.
  Doc comments, `doc.go`, `template.yaml`, `pattern/PATTERN-landing.md` and the change description say so.
  `TestTimeToFinalize/CurrentRowPastItsMedian` became two rows, with a `Loosened-Check:` line on the commit.
- **F4**: new `internal/loomcli/landinggather_integration_test.go` (`TestGatherRuns`).
  It covers a running and a paused run, and runs with no worktree, origin record or status file.
- **F5**: `TestFinalize_WaitsForItsBatchOnAFirstPassOnly` in `internal/landingshed/finalize_gate_test.go`.
- **F6**: new rows in `TestGatherBatch`, `TestRowMedians` and `TestTimeToFinalize`.
- **F7**: `rowVisit` carries a length that `rowMedians` reads.
- **F8**: a failed pause read goes through the same Warn as the other failed reads.
- **F9**: the orch's landing-halts role file and the Finalize row comments of the four recipes name the wait.
- **F10**: `pattern/PATTERN-daemon-wakeups.md` lists the batch wait.

After the report was first written, a check found two comments wrapped mid-sentence and stopped before any test.
Both are rewritten as one sentence per line:
the doc comment of `TestFinalize_WaitsForItsBatchOnAFirstPassOnly` and the overdue sentences on `timeToFinalize`.
The repair changes comments only.

The change description passes `lym loom validate-description`.
Its Tests section now names the new tests in place of the line saying `gatherRuns` was uncovered.
Its bullet on runs at Finalize is unchanged.

Gate: tier0 over `internal/landingshed`, `internal/loomrecipe`, `internal/orchengine` and `cmd/lym` passed after the last edit,
as did tier1 over `internal/landingshed`.
`TestGatherRuns` ran at tier1 and passed.

## Self-check

- fix-code-correctness, MEDIUM, a resumed run reads as overdue: fixed differently from a code change.
  The history stamps no start for a call under way, so the time cannot leave halts out; the texts now state it.
- fix-code-correctness, MEDIUM, a folded entry's span holds idle gaps: fixed.
- fix-proposal, MEDIUM, the overdue rule drops resumed runs: same as the first line, fixed in the texts.
- fix-proposal, LOW, a folded entry's span holds idle gaps: fixed.
- fix-consistency, MEDIUM, `spent` counts gaps the medians leave out: same as the first line, fixed in the texts.
- fix-consistency, LOW, texts claim a folded entry's gaps are not counted: fixed.
- fix-consistency, LOW, the change description's failed-read bullet omits the pause record: fixed.
- fix-consistency, LOW, `doc.go` and `template.yaml` omit the own-entry end of the wait: fixed.
- fix-affected-set, MEDIUM, a folded entry's span holds idle gaps: fixed.
- fix-affected-set, MEDIUM, a run resumed at the same row is overdue at once: same as the first line, fixed in the texts.
- fix-affected-set, LOW, the `Call` and `BatchWaitMin` comments and the end lists are stale: fixed.

## Disputed

None.

## Deferred

None.

One limit remains from F2, stated in the code and the change description:
a run resumed after a halt or pause longer than its row's median plus the window is not waited for until it leaves that row.
It costs a missed batch, never a wrong landing.
Removing it needs a start stamp for the call under way in the run's status.

## Rulings

None.
