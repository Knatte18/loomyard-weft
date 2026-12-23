```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed test code and the two `pull.go` comments. I worked by reading and ran no tests.

**List: each function or branch, the case I ran, the result**

`localwrites_integration_test.go`
- `commitFiles`: content `""` on a present file removes it, and on an absent file is fatal. Correct.
- `requireStaged`: with no wanted paths, `slices.Equal([], nil)` is true. Correct.
- `writeEmptyCommits`: unborn `HEAD` with a staged file, a clean root commit, then a born `HEAD` clean and staged. Correct.
- `writeCommits`:
  - Nil list and an unchanged `a.txt`, with `wip.txt` staged: the commit fails, the scoped diff is empty, and the answer is false. Correct.
  - Path commit with the same and with changed content, a missing path, and a submodule bump followed by a reset. Correct.
- `stageChanges`: `notes` against `notes-old.txt`, a glob, a nil pathspec, and a deletion. `ignored.txt` survives the clean, but `info/exclude` keeps it out of every later status. Correct.
- `writeCherryPicks`: clean, already carried, conflict, empty from the start, absent, and a locked branch ref. The lock is removed before each abort. Trimmed ` M a.txt` still differs from staged `M  a.txt`. Correct.
- `resetKeepingChanges`: unrelated dirt, then dirt in the way. Correct.
- `rewriteHistory`: import on a base and from an empty base, then expiry of both reflogs. Correct.

`merge_integration_test.go`
- `branchWith` and `fork`: nil on either side gives the base commit as tip or head. Correct.
- `outcomes`:
  - All seven rows classify as `mergeWithoutCommit` does.
  - The "same change" rows add `ours.txt`, so the two sides cannot become one commit.
  - A failed row's `continue` is cleared by the next `fork`'s hard reset.
  - `merge.ff=false` stays set after the last row, but the later merges pin `--ff-only` or `--no-ff`. Correct.
- `conflictAndAbort`, `fastForwardAndCommitTree`, `octopus`: correct, including the refused mid-merge commit, whose staged file the closing reset clears.

`push_integration_test.go`
- `installPreReceive`: an absent log counts 0, and the hook is removed when the step ends. Correct.
- `firstPush`, `defaultDestinations` (each row has its own branch, so no row can mask another), `rejectedPush`, `authRefusal`: correct.
- `leasedUpdates`: `errors.Is(err, nil)` is true only for a nil error, so the nil rows are strict. Correct.
- `remoteDeletes`: present, absent, same tail, stale lease, absent lease, and an unreachable path. Correct.
- `leasedTagDeletes`: 66 tags with a cap of 64 make two pushes, with both failing leases in the first. Correct.
- `pushRounds`: all three rows are correct. The unreachable remote leaves origin's count at 0.
- `unrecordedPushes`, `dropTracking`, `fetchAndPull` (one-run fetch, two-run fetch, `fetch.all`, transport and non-transport failures): correct.

`remoterefslock_integration_test.go`
- `startUnderHeldLock`, `requireAllWaiting`, `releaseAndWait`, on passing input: correct.
- `requireAllWaiting`, when a call returns early: the test stops with the lock still held. **Not correct**, finding 1.
- `awaitLanded`:
  - Passing input, with an absent ref read as `""`: correct.
  - A push that fails before its transfer: **not correct**, finding 2.
  - Deadline reached: the lock stays held, finding 1.
- Moved tracking ref: `later` descends from `ahead`, so only the `keepNewer` rule keeps it there. Correct.
- `fetchAndPushAtOnce`: the goroutines never touch `tips`, and the channel holds all eight results. Correct.

Other files
- `newBranch`: distinct messages keep sibling tips distinct within one second. Correct.
- `invalidargs_test.go`: every new row returns `ErrInvalidSHA` before git, for `abc` and for `--help`. Correct.
- `remoterefsgate_integration_test.go` and `upstream_integration_test.go`: moved, with behaviour unchanged.
- `pull.go`: comment changes only, and both are true.

**Findings**

1. **LOW, design**: `internal/gitrepo/remoterefslock_integration_test.go`, `startUnderHeldLock`, `requireAllWaiting`, `awaitLanded`.
   - **Summary:** a failure while the lock is held never releases it. Only `releaseAndWait` calls `h.release`, and the `t.Fatalf` calls before it skip that.
   - **Effect:** the other calls stay blocked for the rest of the test binary. The process-wide state `HoldRemoteRefs` takes (pause-gate admission and `HoldHostWaitsUnslept`) also stays held. The deleted tests released through `t.Cleanup` guarded by a `released` flag.
   - **Fix:** register a `t.Cleanup` in `startUnderHeldLock` that releases the lock when `releaseAndWait` has not.
   - **Evidence:** diff part 7, lines 158-206 (new helper), 213-229, 259-272 and 396-423, against the removed cleanup at lines 241-245 and 292-296. `internal/gitrepo/remoterefslock.go:69-79` shows the process-wide holds.

2. **LOW, design**: `internal/gitrepo/remoterefslock_integration_test.go`, `awaitLanded`.
   - **Summary:** a push that returns an error before its transfer lands is misreported.
   - **Effect:** `awaitLanded` never looks at `h.results`. It polls for the full 30 seconds, then fails with "want the transfer of … to run outside the lock", and the push's own error is never printed. The deleted `pushUnderHeldLock` selected on the call's return at each poll and failed at once with that error.
   - **Fix:** have the poll also receive from the results channel and fail with the call's name and error.
   - **Evidence:** diff part 7, lines 394-423, against the removed select at lines 304-310.

**Tool calls:** none. I created no throwaway repository.
