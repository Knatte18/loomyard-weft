---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/sync.go#PusherSync
    summary: The board pusher still commits ("board sync" in commitDirty), though the board entry's Idea asks that the pusher only push; no ruling, trailer or added entry covers the departure.
    fix: "Leave the code in place and defer this finding to the run's parent for a ruling. The two choices: accept the departure (the pusher keeps commitDirty, since heddlecli/cli.go:189, cmd/lym/stencilseed.go:62, hubreconcile/walk.go:234 and tendercli/deps.go:163 start the pusher to commit files they write outside the board write section), or widen the scope so each of those writers commits its own files under the board write lock and PusherSync then drops commitDirty and only pushes."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/boardengine/statuspushed_integration_test.go#TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin
    summary: No test pins that a write through boardCriticalSectionRollingBack commits its files; both rows pass with commitBoardFiles removed, because the done mark's pull commits the leftovers itself.
    fix: "In the AfterARunStatusWrite row's before func, after board.SetRunStatus succeeds, assert that uncommittedBoardFiles(t, f.boardDir) is empty (t.Errorf(\"board files left uncommitted after SetRunStatus = %v; want none\", left)), so the row checks the write's own commit ahead of the done mark's pull. Unverified: that the spawned board pusher (spawnSync in boardCriticalSectionRollingBack) cannot commit the files first in the test binary and mask a broken commitBoardFiles; check what syncExecutable resolves to under the test and, if it starts a real pusher, assert on the HEAD commit's message being boardWriteCommitMessage instead."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccore/doc.go:106
    summary: The package doc's account of the Bolt pull omits the new leftover-commit step and still says it skips a dirty board unqualified.
    fix: "In internal/fabriccore/doc.go's Bolt pull paragraph, add a sentence that under the locks the pull first commits the uncommitted files a registered Bolt replayer claims, and change 'It skips a failed fetch, a dirty board and a diverged one.' to skip a board dirty with a file no replayer claims, a failed fetch and a diverged board."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/runners.go#runCommit
    summary: The runCommit doc comment lists the Slug, Fork, neither and code-store cases but not the new board-checkout case.
    fix: "Add a line to runCommit's doc comment: of the board checkout it commits Paths in the checkout at Path, for a verb that holds its board write lock, and produces the commit."
---

### [MEDIUM] The pusher still commits, against the entry's "the pusher only pushes"

**Location:** `internal/boardengine/sync.go#PusherSync`
**Issue:** The board entry's Idea asks that every board write commit its own files and that the pusher only push.
The diff builds the first half; `PusherSync` keeps `commitDirty`, and the new `doc.go` text says the pusher "also commits what other writers of the Bolt checkout left uncommitted".
The change description argues the departure, and the callers it names do start the pusher to carry their own files.
No ruling, `Added after Discussion` entry or `Pattern-Departure:` trailer records it, so it is the writer's own call on scope and needs the parent's ruling.

### [MEDIUM] The write section's own commit is untested

**Location:** `internal/boardengine/statuspushed_integration_test.go#TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`
**Issue:** The test's doc says "A run status write commits the files it saved and rendered", but neither row asserts it.
With `commitBoardFiles` removed, the `AfterARunStatusWrite` row still passes: the done mark's pull reads the run status write's renders as leftovers and commits them.
The commit at write is the entry's main fix for a landing that broke twice, so its break should fail a test.

### [LOW] fabriccore's package doc misses the leftover commit

**Location:** `internal/fabriccore/doc.go:106`
**Issue:** The doc reads "It skips a failed fetch, a dirty board and a diverged one." and names no commit step; a board dirty only with its own files is now committed, not skipped.

### [NIT] runCommit's doc misses the StoreBolt case

**Location:** `internal/fabricengine/runners.go#runCommit`
**Issue:** The doc enumerates the cases the switch takes and leaves out the one this diff adds.

## Rejected

- None.
