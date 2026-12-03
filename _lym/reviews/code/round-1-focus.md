---
round: 1
focus:
  - "internal/driftengine/judgesnapshot.go, path mapping and wiring: trace production Deps.JudgeParent through the snapshot, the comparison and the resume path. Do the kept paths from Files.KeptRecordPath resolve to the files `lym loom parent-review answer` writes in the records checkout, in both recordsCheckoutPath (Take) and worktreeRel plus records.Root (Changes), and is JudgeParent set wherever the guard compares?"
  - "Write set of one judge ask: follow recording the ask, answering it, and every other way it ends (timeout, close, clear on resume, seeding from the kept copy). Does each records path lym writes or commits there pass the guard, including the case where the comparison runs between lym's write and its commit?"
  - "judgeAskCopies, what the exemption admits: it derives report paths from ask numbers and trusts seeds read from a file the judge session can reach. Can a record that passes the checks exempt a non-judge ask's report copy (for example through a duplicated or renumbered Number), or hide a removed, reordered or altered non-judge ask or report copy? Compare the result with the bound stated in internal/driftengine/doc.go and in the change description."
  - "judgeAskCopies and TakeJudgeSnapshot, failure paths: how do an undecodable kept record, an undecodable snapshot copy, a missing snapshot copy (including a snapshot taken before this change) and a deleted kept record or report copy behave? Does each end as a named change or an error with a way forward, and can any of them leave a resume halting again? Also check whether ReadParentAskCopy's locking creates or changes anything inside a checkout the guard compares."
  - "The claims in _lym/landing/summary.md, notably that only lym writes drift judge asks, that a resume clears the earlier ask of the same session, and the Merge danger door and blast radius: does the code bear each out?"
---

Seed focus for round 1.
The entries aim at the new guard exemption in `internal/driftengine/judgesnapshot.go` and the lym writes it is meant to admit.
