---
round: 1
focus:
  - "Refusals per verb (record addition on D2): for each removed test or row of a refusal in the fabriccore diff (add preflight including the parent refusals, clone and clone checks, pair branch and adopt, checkout, reconcile, junction unwiring), which kept test drives the same refusal through the same verb? Check also that the three stop rows added by 1eabf51a1 reach the refusal by the rule itself."
  - "Records and run state (record addition on D2): does any removed row or assertion in records layout, correspondence, trailer, warp binding, origin record, exclude lines, health or pair-push tests alone guard against a record or a state being written wrong, without being kept or moved into a kept flow?"
  - "D2 and D7 standard on the large deletions (health, hubworkspace, recordslayout, reconcile, junctions, clonechecks, namesets, takeover, answer): does any removed test alone guard W, G, P or U, and does each rule that no other test reaches (the D7 named list) still have a row per outcome?"
  - "Read order as a guard: among the removed read-order rows, is any one of the orders D7 keeps (tag before delete, lock before read, probe before removal) or a read ahead of a reset? Does walkAdd and the remaining rows still fail when that order breaks?"
  - "Shared walk driver: do the walks rebuilt on flowwalk_test.go (cleanup, remote sweep, removal, teardown child, records landing) behave as the drivers they replaced on failed outcomes and rereads, so kept tests still check what they say? Is any walk driver differing only in names left beside it?"
  - "Scope and commit messages: compare the kept-list and cut-list tables of D7 with the files touched and left, including tables of the C1 small set not trimmed and any trimming of tests that belong to C2 or C3; compare each Loosened-Check line with the rows actually removed, and look for removals no line or D-ruling covers."
  - "Leftovers: does any comment, doc, pattern background or guard list still name a test, helper or file this diff removed or renamed, or either removed field?"
---
Seeded from the decision record (with its later additions) and the diff's shape: mostly test deletions in internal/fabriccore, two dead fields, and one new test helper file.
