# driftengine: exempt the judge's own parent-review ask from its guard

With `drift.judge_ask_parent` on, answering the judge's ask with `lym loom parent-review answer`
halted Drift-Verify with `the judge session changed what it may not`.
The answer writes the tracked ask record and report copy under `_lym/kept/asks/` in the records checkout,
and the judge guard counted both as the judge session's changes.
`lym loom resume` halted again on the same files.
The guard now exempts those copies when every ask the record adds or changes is the judge session's own.

Closes #373

## Design decisions

- **Own spawn only.** An ask is the session's own when its seed matches the spawn id in the open judge session mark.
  Asks of other drift judge spawns and of reviews are not exempt.
  With no spawn id, no kept ask record, or no `Deps.JudgeParent` that keeps copies, nothing is exempt.
- **What is exempt.** The kept `asks.json` and the report copies of the spawn's asks.
  Every ask the snapshot held must stay in its place under its number, no two asks may share a number,
  and every added or changed ask must be the spawn's.
  Otherwise nothing is exempt and the guard names the files as before.
- **Report paths.** An earlier ask whose report path differs only in its directory counts as unchanged,
  because restoring the live ask record from its kept copy repoints those paths.
- **Snapshot base.** `TakeJudgeSnapshot` now copies the kept `asks.json` beside the snapshot record.
  A snapshot without that copy, such as one taken before this change,
  is compared against the record at the snapshot's records head.
- **Undecodable copy.** A record that does not decode exempts nothing rather than returning an error,
  so the guard names the file with its usual restore instructions.
- **Accepted blind spot.** An edit of the kept ask copies that changes only the session's own asks goes unseen,
  as does one that changes only the directory of an earlier ask's report path.
  `internal/driftengine/doc.go` states both.
- `internal/burlerengine` exports `KeptRecordPath`, `KeptReportPath` and a new `ReadParentAskCopy` for the guard.

## To check by hand

- `judgeAskCopies` (`internal/driftengine/judgesnapshot.go`) matches asks against the open session's spawn id only,
  not against every drift judge spawn.
  Check the seed comparison; the `JudgeAskOfAnotherSpawnIsNamed` row covers it.
- The same function exempts nothing when two asks share a number or an earlier ask's number moved,
  so a judge ask cannot exempt a non-judge ask's report copy by taking its number.
  Check the number test; the `JudgeAskRenumberedIsNamed` and `JudgeAskSharingAReviewAsksNumberIsNamed` rows cover it.
- The `JudgeAskAnsweredBesideAnEarlierReviewAskIsNoChange` row of `TestJudgeSnapshot`
  (`internal/driftengine/judgesnapshot_test.go`) covers the snapshot's copy of the ask record.
  Check that it records the review ask before the snapshot and expects no change after the judge's ask is answered.
- `judgeAskCopies` exempts nothing for an undecodable ask record instead of returning a bare error.
  Check the decode-failure returns there and in `snapshotAskRecord`.
  The `UndecodableAskRecordIsNamed` row covers the records checkout's copy;
  no row covers an undecodable snapshot copy or an undecodable record at the snapshot's records head.
- The reported sequence, a live run with `drift.judge_ask_parent` on where the parent answers the judge's ask,
  was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** drift
