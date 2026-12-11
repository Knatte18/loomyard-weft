# Keep a live run's prebuilt binary and name only the fixer's commits

Two defects showed up when Finalize halted on a test run that had been hibernated for hours.

**The prebuilt store pruned a binary that a live run was still using.**
The prune judged an entry by its modification time alone, so a suspended host made a binary in use look stale.
The run's tests then failed on the missing file, and Finalize spent its fixer attempts on them.

**The spent-fixer halt named commits the fixer never made.**
Its range ran to the current HEAD, so it took in later parent merges and other commits.

Closes #432
Closes #433

## What changes

- A run holds the stored binary until its cleanup. The prune and the farm cache trim leave a held binary in place.
- The prune logs what it removes. The farm cache trim can stay over its target when the excess is held.
- A failed run whose binary vanished is reported as having judged no code.
  Parent-Align, Finalize and the verify after a fixer turn run such a call once more.
  A second loss there is not handed to a fixer, and a landing halt for it has the new `prebuilt-lost` halt kind.
  PR-Review does not rerun: it halts on the first loss.
- `prebuilt-lost` is a transient halt kind, beside `budget-only` and `memory-pressure`.
- The spent halt names `Baseline..FixerHead`, where `FixerHead` is the HEAD at the end of the fixer's last turn.

## Design decisions

- **The hold is a file lock, not a timestamp refresh.**
  A run takes a shared lock on `<binary>.hold`, which lasts through a suspend and ends with the process.
  A second lock beside the store directory keeps removals from running while a hold is being taken.
  A removal that cannot take that lock at once does nothing.
- **Two separate output lines.**
  Each failed run that lost its binary prints a notice.
  The call prints the line that marks it unjudged only when no other failed run judged the code.
  A memory pressure stop among the unjudged runs takes precedence.
- **A lost binary outweighs that run's own failures.**
  A run that lost its binary counts as unjudged even if some of its failures are real.
  Where the call is rerun, the rerun judges them; elsewhere they wait for the next run.
- **Some spent halts name no range.**
  That is so when no fixer turn was recorded, including attempt records written before this change.
  It is also so after Finalize moves the baseline past a parent merge, which clears `FixerHead`.
- The empty-tier check moves unchanged from `internal/gatecli/tierrun.go` to `emptytier.go`, for the file length cap.

## To check by hand

- **The farm cache trim and holds** (`internal/farmserve/trim.go`).
  The concern is that the trim ignores holds.
  It now removes prebuilt binaries through `gaterun.RemoveUnheldPrebuilt` and never lists hold files on their own.
- **The fixer's head after an unchecked turn** (`internal/landingshed/fixerrun.go`).
  The concern is that a turn that never reaches the post-turn check, such as a timeout, leaves its commits out of the range.
  The head is now also recorded when the session ends.
  A process killed in the middle of a session still records nothing for that turn.
- **Tests for the hold and the lost-binary output** (`internal/gaterun`, `internal/gatecli`).
  The concern is that no test pins that a run takes the hold or prints the notice.
  Check that the added tests cover both, including the copies path.
- **How the lost-binary line is read** (`internal/gatecli/closing.go`, `internal/verifytree/verify.go`).
  The concern is that one run's lost binary marks the whole call unjudged, hiding another run's real failure.
  The notice and the closing line are now separate, as described above.
- **Removing the hold file** (`removeUnheld` in `internal/gaterun/prebuild.go`).
  The concern is that the prune unlinks a hold file that a run is locking.
  The entry's lock is released before the removal, because Windows deletes no open file.
  Only the exclusive store lock keeps a new hold out in that gap.
- **Mixed binary versions.**
  A binary built before this change prunes by age alone and ignores holds.
  While such binaries share a store, a held entry older than the retention can still be removed.

## Merge danger

**Door:** two-way
**Blast radius:** verification
