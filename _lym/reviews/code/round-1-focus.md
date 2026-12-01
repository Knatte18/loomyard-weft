---
round: 1
focus:
  - "Behaviour preservation (D5) in the anchor change: compare internal/fabriccore/anchorchange.go and internal/fabricengine/anchorchange.go with the base code. Do kind, landed verdict, refusal order and error type, step order, undo (the failed weft write lock and killed-run cases included), locks held, mutation records and message bytes match?"
  - "Behaviour preservation in Commit: in internal/fabriccore/commit.go and internal/fabricengine/commit.go, are phases, reads, refusal order, the secret-path pre-lock fact (same path set the commit would stage, per the arbiter entry), tag validation, correspondence write and partial-failure results the same as before, with no added git process on any path (D2)?"
  - "Behaviour preservation in the other moved rules (trailer, correspondence, anchor marker/stop/target/move record, records layout, probes and reads): does each engine caller still read what it read, in the same order, and does each message and error type survive? Check that every concern the board entry's Delivers line names has its rules in internal/fabriccore, index, committedfile, commitweftpaths, recordsgit and snapshotuncommitted included."
  - "The two guards: do internal/fabriccore/imports_enforcement_test.go and internal/testkit/scankit/scankit.go enforce D12 and D13 as worded? Check build-tagged and external test files, test files in subdirectories, production files under every build tag, and which imports of a kit the admitted-kit rule lets through."
  - "Test deletions and loosenings: for each removed test or assertion in the range, is the named successor present and no looser, is each loosening covered by a Loosened-Check trailer with a measured cause, and does any rule lose its only guard? Include the rows the TestAnchorChange, TestTreeAnchor, TestMoveInProgress and TestTrailerCommits changes drop."
  - "The added entry 'The restructure cuts fabric's test code': fabric test lines in this range add more than they remove. Which new core rows duplicate each other or a kept engine test, and which kept engine tests are now wholly held by a core row (the cross-verb livestate, onerepository_lifecycle, droplocal tests and export_test.go included)?"
  - "docs/research/speed/fabric-core-remeasure-2026-12-01.md against D10: its 'after' commit predates later commits of this range that change fabric tests and code. Do its figures and its 'final code' claim still describe the tree at HEAD, and does it record every measure D10 lists?"
  - "New or changed prose: do pattern/PATTERN-fabric-core.md, pattern/PATTERN-fabric-boundary.md, the doc.go files and new comments state only what the code and guards at HEAD do, and use 'action list' and 'snapshot' rather than 'plan' for the core's output and input (D11)?"
---

Seeded from the decision record, the plan overview, the commit messages of the range and the diff stats.
The entries name questions to settle, not conclusions.
