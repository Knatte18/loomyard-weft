```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function or branch the diff adds or changes on one concrete input.

**Cases run**
- `SessionDir`, relative or empty owner: returns an error before creating anything. Correct.
- `SessionDir`, new absolute owner: makes the 0700 directory, then writes the owner file. A sweep that runs between the two sees no owner file and keeps the directory. Correct.
- `SessionDir`, owner path that does not exist yet: the call succeeds and records an owner that is already gone. Not correct (F1).
- `writeSessionOwner`, owner file already there: returns nil without reading it, even when the file names a different owner whose path hashes to the same name. Not correct (F2).
- `writeSessionOwner`, CreateTemp, write or Close, or Rename fails: the temp file is removed and the errors are joined. The directory is left with no owner file, so no sweep ever takes it, and the start is refused. Correct as documented.
- `sessionOwnerGone`, for each of: entry is a file (`sX.owner` or a CreateTemp leftover), entry is a link, owner file missing, owner file names a relative path, owner exists, owner gone, Lstat of the owner fails with EACCES. Results: false, false, false, false, false, true, and a failure each sweep. Correct.
- `removeSessionDirectory`, directory removal fails: the owner file stays, so the next sweep retries. Correct.
- `removeSessionDirectory`, directory removed but the owner file's `os.Remove` fails: the owner file leaks for good (F4).
- `Sweep(true)`, a dead run directory `r1` that owns `sX`: entries are listed in name order, so `r1` is removed before `sX` is judged, and `sX` goes in the same pass. Correct.
- `Sweep(false)` on the same tree: `r1` is not removed, so `sX` is not listed. The dry run lists fewer candidates than the apply removes (F3).
- `Sweep`, outer `err` reused across the switch: every branch assigns it before it is read. Correct.
- `strandSessionOwner`:
  - run record found: returns the run directory. Correct.
  - no run record, opened session found: returns the session directory. Correct.
  - neither found: returns `worktreeRoot` with no warning. Correct.
  - unreadable run record: skips the opened-session lookup, warns, returns `worktreeRoot`. Matches its doc.
  - opened-session lookup fails on an unreadable record: warns, returns `worktreeRoot`. Correct.
- Launch key against revival key: the launch uses `filepath.Join(runDirRoot(cfg, r.anchorPath), runID)` and the revival uses `filepath.Join(runDirRoot(cfg, paneDir), name)`. They match when `paneDir` is the anchor path, as `recordRevivalTented` already assumes. Relaunch uses the same `run.runDir`. Correct.
- `reviveRecordingTented` with tenting off: the owner is `worktreeRoot`, which nothing uses. Correct.
- `CodeRunConfinement`:
  - tenting off: owner is `""`, and `codeRunConfinement` returns before using it. Correct.
  - tenting on, `lymtemp.Dir` fails: returns an error that names the way forward. Correct.
- `operatorLaunchInTenter`, `lymtemp.Dir` fails: refuses with a way forward and starts no session. Correct.
- `checkTenterStart` for a fresh launch: `runDir` is created by `createRunDir` before `prepareLaunch`, and every failure path runs `RemoveAll(runDir)`, after which the next sweep frees the directory. Correct.
- `checkTenterStart` for an opened session: depends on the engine (F1).
- `forAgent` with `tmpdir` declared: passes `sessionOwner` on. Correct.

**Findings**

F1. BLOCKING, design. Location: `internal/shuttleengine/open.go:201`, with the root cause in `internal/lymtemp/session.go:161`. A Codex opened session's temp directory can be swept before or while the session runs.
- Open passes `openSessionDir(r.anchorPath, token)` to `launchWithTenter` as the owner (open.go:196-201).
- `codexengine.OpenLaunch` "writes nothing into the directory it is given" (codexengine.go:350-355). The directory is first created by `saveOpenRecord`, after `AddStrand` (open.go:228).
- So `SessionDir` records an owner path that does not exist. Every lym process start sweeps the root (`newRun` calls `r.Sweep(true)`, run.go:46). A sweep in that window removes the directory and its owner file.
- After that, the tenter check, or the pane's tenter start, gets a `tmpdir` grant naming a missing path, or the live session's TMPDIR is gone.
- When `saveOpenRecord` fails, which is only logged at Warn (open.go:228-230), the owner never exists. The session's TMPDIR is then removed at the next sweep while the session runs.
- `SessionDir` accepts an owner that does not exist yet, so nothing catches this. Claude's `writeOpenFiles` creates the directory first, so only Codex is hit.

F2. LOW, design. Location: `internal/lymtemp/session.go:178-181`. `writeSessionOwner` keeps an existing owner file without comparing it to `owner`.
- The name carries only 4 bytes of the SHA-256. When two owners collide, the second session shares the first one's directory.
- That directory is swept once the first owner is gone, while the second session may still run.
- The change creates one owner per run instead of one per worktree, which multiplies the number of names that can collide.

F3. LOW, design. Location: `internal/lymtemp/sweep.go:57-80`. The dry run does not list the same candidates the apply removes.
- With `apply` false, a session directory whose owner is a dead run directory in the same root is not listed: the run directory is still there when the session entry is judged.
- With `apply` true, the run directory is removed first, so the session directory goes in the same pass.
- `doc.go:27` says "With apply false the sweep removes nothing and lists the same candidates." That is false for this case, and `lym cleanup`'s dry run uses this path (cleanupcli/segments.go:161).

F4. LOW, design. Location: `internal/lymtemp/session.go:224-229` and the CreateTemp in `session.go:183`. An owner file whose directory is gone is never swept.
- `removeSessionDirectory` can remove the directory and then fail to remove `<dir>.owner`. A crash between CreateTemp and Rename leaves `<dir>.owner.<rand>` behind.
- The sweep only considers directories: `sessionOwnerGone` returns false for a non-directory. So these files leak in the temp root for good.

Throwaway repositories created: none.

Tool calls:
1. `sed` of `internal/lymtemp/sweep.go:85-200` and `root.go:36-50`: `removeRunDirectory`, `ownerDead` and `MkdirPrivate` bodies, which the diff calls but the manifest did not show.
2. `sed` of `internal/lymtemp/area_root.go:25-80` and a grep for `OpenAreaRoot` callers: to check whether another process sweeps an area root and judges owner paths from a different view. This was inconclusive, and I raised no finding on it.
