# Drift judge guard allows kept copies of the judge's parent-review asks

With `drift.judge_ask_parent` on, the drift judge asks the parent orch to agree with its rulings.
Recording that ask, and the parent's answer with `lym loom parent-review answer`, mirrors the ask record and the answer's report under `_lym/kept/asks`, and those copies get committed.
The judge snapshot guard counted both files as changes the judge session made, so Drift-Verify halted with `the judge session changed what it may not`, and a resume halted again on the same files.

## What changes

- `TakeJudgeSnapshot` also copies the kept ask record (`_lym/kept/asks/asks.json`), when the records checkout holds one, beside the snapshot record.
- `JudgeSnapshot.Changes` exempts the kept ask record's copy and the report copy (`ask-<n>.report.yaml`) of each drift judge ask in it.
  The exemption holds only when the record keeps, in its place, every ask the snapshot's copy held, and every ask it adds or changes carries a drift judge's seed.
  A Code-Review ask added, or an earlier ask changed, during the session is still named as a change.
- `burlerengine` exports `ReadParentAskCopy`, `ParentReviewFiles.KeptRecordPath` and `ParentReviewFiles.KeptReportPath`, so the guard reads the ask record through its one reader.
- The `driftengine` package doc names the new exemption and its bound: an edit of the kept ask copies that changes only drift judge asks goes unseen.

## Design decisions

- The exemption checks the asks' seeds rather than the paths alone, so the guard still catches a change to any ask that is not the drift judge's.
- It admits every drift judge seed rather than the current spawn's alone: only lym writes drift judge asks, and a resume clears the earlier ask of the same session, so the spawn id would add no protection.

## Tests

`TestJudgeSnapshot` gains three rows driven through the real ask writer in `burlerengine`:
a judge ask answered and committed names no change, the regression that halted the run;
a Code-Review ask ended beside a judge ask names the record;
and a Code-Review ask added names the record.

## Merge danger

**Door:** two-way
**Blast radius:** drift
