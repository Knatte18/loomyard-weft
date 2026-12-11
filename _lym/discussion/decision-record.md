## Goal

```markdown
From `docs/research/run-time-savings-study.md`, rank 1.

In the week of 2026-12-05 to 2026-12-11, 79 of 334 landed darn runs had Finalize tier 2 failures only in `cmd/lym` and `internal/pattern`, and 99 had one there.
The most frequent: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (67 runs), `TestCLIForm_EveryCommand` (21), `TestOverview_RealFilePassesCheck` (15).
The repository-wide guards carry `//lym:only parent-align finalize` (for example `cmd/lym/filelength_test.go:106`), and the `darn-write` and `code-burler-fix` keys run scope `own`, so neither package runs before Finalize unless the diff changes it.
Each such failure costs a landing fixer session (median 359 s), a fix review and a second whole-tree call (median 181 s), about 9.5 minutes.

## Change

Run the `cmd/lym` and `internal/pattern` guard tests once the writer is done, before Code-Review, whatever the diff,
and hand a failure to a gate fixer session, never back to the writer:
the guards fail as often there as in Finalize, and a writer turn is the dearest turn a run has.
The guards cost about 9 s a call.
The saving is Finalize's landing fixer and its second whole-tree call, moved earlier to a cheaper fixer on a smaller tree.

Finalize keeps running every tier on the whole tree; this change adds the early guard pass, it narrows nothing.
Size: small to medium; find where a gate fixer already runs in darn and reuse it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - guard-fixer-note-skips-row-gate-call (class design, severity MEDIUM, open in rounds 1)
  - pattern-gate-slot-misses-guard-pass-site (class consistency, severity MEDIUM, open in rounds 1)
  - summary-claims-nothing-narrowed (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
