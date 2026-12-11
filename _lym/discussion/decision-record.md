## Goal

```markdown
Two loom records written with a truncating `os.WriteFile`, which a kill or a full disk leaves empty or partial.
Both fixes write through `fsx.AtomicWriteBytes`.

## A torn arbiter attempt record fails every arbiter read of the run

`writeArbiterJSON` (`internal/loomengine/arbiter.go:398-410`) writes each arbiter record with a truncating `os.WriteFile`.
It writes `attempt.json` (`arbiter.go:109`), and `internal/shedarbiter/call.go` rewrites that existing file in place when it extends the deadline and when it records a started arbiter;
the envelope (`arbiter.go:304`) and the in-flight marker (`arbiter.go:376`) go through the same helper.

A kill or a full disk between the truncate and the write leaves `attempt.json` empty or partial.
`ListArbiterAttempts` (`arbiter.go:130-153`) returns an error for any attempt directory without a readable `attempt.json`, by design, since the attempt count is the spawn budget.
Every later arbiter call, hold reading and driver wiring read of that run's arbiter directory then fails on the same error until someone deletes the directory by hand.

Fix: write the records through `fsx.AtomicWriteBytes`.

## The decision replace verb writes and restores the record in place

The replace verb writes the run's decision record through `writeRecord`, which is `os.WriteFile(recordPath, ...)` (`internal/loomcli/decision.go:1797`), a truncating write.
When that write fails, the rollback at `decision.go:1627-1629` rewrites the prior bytes with the same truncating call, and `restoreRecord` (`decision.go:893-900`) does the same for the other restore paths.

A kill mid-write leaves the working-tree record empty or partial, and a failed or interrupted rollback loses both the new and the prior text from the working tree until someone restores it from the last commit.
The verb holds the decision lock, but readers of the record that do not take that lock, such as the writer sessions and the drift reads, can see the truncated file and read it as an empty or broken record.
`discussionrecord.go:71` already writes the same kind of record through `fsx.AtomicWriteBytes`.

Fix: write and restore the record through `fsx.AtomicWriteBytes`.
```

## Scope

## Decisions

### Added after Discussion (arbiter, 2026-12-11): No test seam

Decision: The writeRecord closure that newDecisionDeps wires for the decision replace verb (internal/loomcli/decision.go:1797) is reached by no test; the gap is accepted and no tier1 row is added for it.

Rationale: The closure is the one line func(data []byte) error { return fsx.AtomicWriteBytes(recordPath, data) }. The replace verb's tests run on decisionFake, so reaching the real closure needs a hub fixture this bug fix does not otherwise need. The same fsx.AtomicWriteBytes call is pinned through restoreRecord by TestRestoreRecordReplacesTheFileWhole, which fails on a revert to a truncating os.WriteFile.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity LOW, open in rounds 1; answered since by: No test seam)
  - replace-whole-tests-open-handle-windows (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-b96def -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run arbiter-attempt-torn-record: Accept the gap. The replace verb's one-line writeRecord closure stays untested, recorded as a No test seam entry, because restoreRecord's test already pins the same fsx.AtomicWriteBytes call and no tier1 row is added.
<!-- /lym:ruling arbiter-r1-b96def -->
