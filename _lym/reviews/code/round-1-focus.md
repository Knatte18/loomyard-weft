---
round: 1
focus:
  - "Behavior preservation in internal/fabricengine/*.go: for each rule moved into internal/fabriccore, does the engine still make the same git reads in the same order, and the same decision on every input the deleted code handled?"
  - "Deleted engine tests (matchparent_test.go, warpbinding_test.go, treeanchor, healthreason, junction_pattern, pull, reflog, reconcile_migrates_markers): does each deleted assertion have a fabriccore row that asserts the same behavior no looser, or a surviving engine test?"
  - "Coverage floor the board entry asks for: after the deletions, does a real-repository engine test remain for each action kind and each flow shape?"
  - "Behavior changes the commits state: a board write now judges every path before recording any file_written entry; the junction check's read errors now name the failed read. Are they correct, covered, and licensed by the board entry?"
  - "New fabriccore rules and table rows: are the tests tautological (expected value computed by the code under test), duplicated, or per-helper tests that a public-surface test already covers?"
  - "builderCallCap lowered from 2035 to 1984: is this a loosened or tightened check, and does the new value match the current builder-call count?"
  - "Comments and the fabriccore package doc: do they name the tooling (board, Sketch, lym) rather than the repository's own subject, and do they follow the repository's constraints document?"
  - "Commit-message claims against the diff: does each 'now fabriccore rules' and 'engine tests deleted' claim hold, and do the commits carry any Loosened-Check or Pattern-Departure trailers the diff needs?"
---

The answer key is the board entry alone: move rules that live only in `internal/fabricengine` into `internal/fabriccore` as table rows, then delete the engine tests those rows cover.
The decision record's other sections are empty, so scope is judged against the Goal text.
