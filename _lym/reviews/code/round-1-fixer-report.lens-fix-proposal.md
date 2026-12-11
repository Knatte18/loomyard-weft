Lens: fix-proposal, challenging the proposals carried out for F1, F2, F4, F5, F6 and F7.

**Finding 1 — LOW.**
- Changed text: `internal/shuttleengine/open.go`, the `os.MkdirAll(sessionDir, 0o755)` placed before `r.launchWithTenter(...)`.
- Summary: The proposal creates the directory before a call that can fail, and the only cleanup is on the later `AddStrand` failure path.
- Evidence: when `launchWithTenter` returns an error, `Open` returns at once and leaves the empty `shuttle-open/<token>` directory behind. A refused tenter check on every attempt leaves one more empty directory each time. `findOpenSession` skips a directory with no record, so nothing reads or removes them, and they stay until worktree teardown. This is a leak, not a correctness break. `os.RemoveAll(sessionDir)` on that error path would close it.

**Proposals I tried to break and could not:**
- F1 (`SessionDir` refuses a missing owner):
  - Revival owners from `strandSessionOwner` (`internal/shuttleengine/tenter.go:325-341`) are the run directory found among the run records, the opened-session directory found by its record, or `worktreeRoot`. Each is read from disk or is the worktree, so each exists at call time and the refusal does not fire on revival.
  - `claudecli` and `AgentConfinement` pass `lymtemp.Dir()`, which is a live run directory.
  - The gate's tenting and shuttleengine tests pass with the refusal in place.
- F4 (`deadRuns` set):
  - `deadRuns` is filled only when a run directory becomes a candidate.
  - In apply mode a failed removal leaves the directory on disk and out of the set, which is correct.
  - A dead run directory can no longer own a live session, so the same-pass removal is consistent with dry-run and apply.
- F6 (orphan owner files):
  - `SessionDir` creates the session directory before it writes the `.owner.<random>` temp file, so a concurrent sweep always finds the sibling directory.
  - In apply mode the directory and its owner file are removed together when the directory entry is reached. The later `.owner` entry then fails its `Lstat` and is not a candidate. In dry-run mode the sibling still exists, so the file is not listed. The two modes list the same candidates.
  - A non-owner file such as `sfoo.owner.txt` would be treated as an orphan, but only for an `s`-prefixed file in a root that only lym writes to.
- F5 (owner-file collision):
  - The second owner's start now fails, where before it silently shared the directory. This is the reviewer's intended behaviour and the error names both owners.

**Tool calls**
- Read `internal/shuttleengine/tenter.go:290-350` to see which owners revival passes to `SessionDir`; my context held only the call sites.

I created no throwaway repositories.
