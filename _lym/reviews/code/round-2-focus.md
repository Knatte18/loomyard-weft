---
round: 2
focus:
  - "internal/driftengine/judgesnapshot.go#judgeAskCopies: which ask entries and report copies does the exemption admit, measured against the board entry's wording about the judge's own ask? Check asks of other judge spawns, an empty spawn id in the session mark, and two asks sharing a Number or an earlier ask changing its Number."
  - "internal/driftengine/judgesnapshot.go#judgeAskCopies and its callers Changes and changedSince: what happens on resume when the kept ask record or its snapshot copy does not decode, or when the snapshot holds no copy while the record already held a review ask? Is every halt or error left with a way forward?"
  - "internal/driftengine/judgesnapshot.go#judgeAskCopies against the live-record seeding in the parent-review ask code (ReadParentAsks, restoreParentReports, keepParentAsks): can a write lym itself makes during the judge window still be named as a change, and does any tolerance for it admit an edit the guard should name?"
  - "internal/driftengine/judgesnapshot_test.go#TestJudgeSnapshot: does a row fail if TakeJudgeSnapshot stops copying the kept ask record while the record already holds a review ask before the judge's ask is answered?"
  - "internal/driftengine/doc.go and the JudgeParent field doc in internal/driftengine/deps.go, and the Design decisions section of _lym/landing/summary.md: do they match what the snapshot records, what the guard exempts and under which conditions, and what reads JudgeParent.Files?"
---
