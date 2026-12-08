# Dobby leaves runs a live batten driver handles to that driver

Two reports of the dobby treating a run as stuck or failing while a live batten driver is handling it.

## A parent dobby drove a nested beam's member runs

A dobby lists as its own every batten run whose parent `DobbyParents.Of` names as its worktree.
That cache kept every answer for the dobby's life.
For a slug with no pair yet, `hubgeom.ParentOf` answers from the board's nearest open beam above the entry,
and that answer changes when the entry moves under a beam or a beam above it opens.
The prime dobby reads the parent of every released task each tick, so it cached `""` for a task released before it sat under a beam.
Once the beam's dobby started that task, the prime dobby listed the run too and gave it passes,
and each pass was refused by the batten driver the beam's dobby already ran.

- `hubgeom.ParentOfRecorded` returns the same parent as `ParentOf` and reports whether the pair's origin record decided it.
  `ParentOf` now calls it.
- `DobbyParents` keeps an origin-record answer for good and a board-decided one only until `ForgetBoardAnswers`,
  which the dobby wiring calls at the head of each tick (`TickStarts`).
  The board is so read again only for slugs that have no pair yet.

## A live driver's refusal counted as a failing pass

A pass refused because another batten driver holds the run exited 1.
`passExited` counted it as a failing pass and, at the third, mailed the orch "batten pass keeps failing".

- `sheddriver.DriveLock` gains `RefusalExit`, the exit code of its refusal, 1 when zero, which `DriveVerb` returns.
- Batten's driver lock sets it to the new `dobbyengine.PassExitDriverLive` (82),
  and `passExited` counts that exit as no failure, as it does a covered pass.
  A hand `lym batten run` refused the same way now exits 82 instead of 1, with the same error envelope.
  The loom driver lock leaves the field unset and still exits 1.

## The run watch told stops the batten driver settled itself

A Worktree-Create row failed on an unreachable origin.
The run watch mailed the failed stop, and then the paused state the driver's relaunch left,
though the driver re-stepped the row on its own and the run went on.

`watchRun` now treats a batten stop read while batten's driver lock is held as it treats a network wait:
it keeps the last reading and owes no line.
The driver lets go of the run only when it hands the stop back, and the next reading then tells it.
A stop the driver settled is never told.
A stop under a pause covering the run or a cancel under way is told at once, as before, since the driver does not settle it alone.
The child's stops are untouched: the arbiter-hold check still governs those.

## Design decisions

- The parent-cache fix keeps the cache for origin-record answers, which are fixed for a pair's life and cost a worktree listing each.
  It re-reads only board-decided answers, once per tick, rather than adding a board-file stamp to the cache.
- Batten's own transient classification is unchanged.
  The report's origin failure was re-stepped by the driver already; only the mail about it was wrong.
- The run watch check uses the driver lock the run listing already reads, so it needs no new read.
  A view kept from an earlier listing can hold a stale lock reading until the next probe tick re-lists every run,
  which delays a handed-back stop's line by at most one probe interval.

## Tests

- `TestDobbyParents_ReadsABoardDecidedParentAgainOnceForgotten` (tier 0): a task first read under no beam reads the beam once it moves under one and the board answers are forgotten.
- `TestDrivePasses_ExitHandling`: the covered-exit case now also runs `PassExitDriverLive` and expects no failure count and no notice.
- `TestDriveVerb`: a new row pins that a held lock refuses with the lock's own refusal exit code.
- `TestRunCmd_HeldRunLockRefusesNamingTheLockPath`: each row now names its expected exit code;
  a held run lock still exits 1, and a held batten driver lock exits `PassExitDriverLive`.
- `TestRunWatch`: two new rows.
  A failed, then paused batten stop under a held driver lock that the driver settles posts no line.
  A failed stop is told once the lock is free, and a covered pause under a held lock is told at once.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
