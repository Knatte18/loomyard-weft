```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside its own lines.

**List: per change, the set found, covered or not**

1. **An exclusive acquire now opens the lock file for writing, truncates it and writes a record; `Release` truncates it again.**
   - Data files used as locks: none found. `judgeRequestLockName` gets `.lock` appended in `recordLock` (`internal/driftengine/records.go:273`). The gate key lock is its own file. Covered.
   - Git state: `refuseTrackedTree` still keeps lock files out of tracked directories. Covered.
   - Existence and identity readers (reed's `SameFile`, `orchengine` cleanup, `driftengine` `ProbeLock`, `netstate`): they read no content or mtime. Covered.
   - File watchers (dobby, runpusher, parentlock, slack relay, `loopwait`): those I read name the files they watch, or watch an inbox that holds no lock. Covered.
   - `internal/lymtemp/sweep.go` `ownerDead`: reads the directory's mtime, which a write to an existing file leaves alone. Covered.
   - Drift's tree snapshot test: a released lock file is empty again, so its content compares equal. Covered.
   - `internal/gateslot/priority.go` ticket mtime: the outcome still holds, but its comment is now false. **Not covered, F3.**
   - `internal/battencli/cleanup.go` orphan scratch age: **not covered, F2.**
   - Host acquires by path in directories a tent can write: **not covered, F1.**
2. **`LockFile` writes and clears the record.** Its only caller is `internal/lock/nofollow.go`, which opens with `O_RDWR`, so the record gets written. `runActiveNoFollow`, `lockHostFile` and `AcquireStateMutationNoFollow` read no content. Covered.
3. **Seven refusal texts changed.** The tests that reach them match on sentinels or substrings that remain (`internal/orchcli/cli_test.go:562`, `internal/boardengine/syncflow_test.go:183`, `internal/heddlecli/cli_integration_test.go:428`, `internal/hubevents/hubevents_test.go:247`). `ErrPushLockBusy` and `ErrCheckTimedOut` are still wrapped. My search of the specs, stencils, plugins and docs found no quote of the old texts. Covered.
4. **`internal/lock` now imports `internal/proc`.** `proc` imports no lym package, so there is no cycle, and `oslock` still imports only the standard library and flock. `go vet` passes for Linux and Windows. Covered.
5. **New on-disk format.** `pattern/PATTERN-sole-parsers.md` lists it. `docs/overview.md`'s package lines are not updated. **Not covered, F4.**
6. **`PrimeLock` comment.** The pinned stuck reasons in `internal/battenshed/produceroutcomes_test.go` are unchanged and still match. Covered.
7. **Stencils, declared PATTERN changes, commit messages.** The diff touches no stencil and the directive declares no PATTERN change. The two commit messages carry no trailer and match the diff.

**Findings**

**F1. BLOCKING, design. `internal/lock/oslock/oslock.go:155` (`recordHolderAt`)**
- **Summary:** Every path-based exclusive acquire now follows a symlink at the lock path, truncates its target and writes JSON into it. `Release` then empties the target again.
- **Before:** gofrs/flock opened the path `O_CREATE|O_RDONLY`, so a planted link could at most create an empty file.
- **Reach:** the agent policy grants a tent write on `${worktree}`, `${records}` and `${bolt}` (`internal/tenting/agentpolicy/grants.yaml:129-139`). Host processes take locks there by path. Examples are the child's driver lock probe (`internal/battencli/dobbyreads.go:210` through `lockHeld` at line 706), `runLockHeld` (`internal/battencli/wire.go:178`) and `reed.lock` (`internal/reedengine/lock.go:253`). A confined session can link such a path to any file the user owns, and the next host probe destroys that file.
- **Rule:** `pattern/PATTERN-tent-git-writes.md:110` says "The host opens a file the tent can write without following a link, and takes only a regular file." `internal/lock/nofollow.go` exists for the same threat.
- **Fix:** write the record only through a no-follow open that is checked to be a regular file and the same file the lock holds. Otherwise write no record.
- I read this from the code and did not run it.

**F2. MEDIUM, design. `internal/battencli/cleanup.go:394` (cause: `internal/lock/oslock/oslock.go:167`)**
- **Summary:** `lym batten cleanup --apply` now restarts the age of every orphan scratch directory it keeps.
- **Evidence:** the age is `fsx.NewestModTime(scratchDir)`, which counts the lock files inside. With apply, the same pass then takes the run lock and the status lock there (lines 403 and 414), and each take and release now rewrites the file's mtime. The comment at lines 391-392 states that hazard for lock creation only. An existing lock file used to keep its mtime.
- **Effect:** an orphan younger than `orphanScratchAge` (24 hours, line 34) that is cleaned at least daily never reaches the bound, so it is never emptied.
- **Fix:** leave lock files out of the age read, or keep the lock file's mtime when recording.

**F3. LOW, consistency. `internal/gateslot/priority.go:228-230`**
- **Summary:** the comment says "a ticket is never written after it is created, so a live ticket's modification time does not change". `lockNewTicket` takes the ticket with `TryAcquireWriteLock`, which now writes the record into it, so the stated reason for the mtime comparison is false.
- **Effect:** I found no wrong outcome. A locked ticket refuses the shared probe before the comparison is reached.
- **Fix:** restate the reason, such as that no holder can write the ticket while the probe holds its shared lock.

**F4. NIT, consistency. `docs/overview.md:447-448`**
- **Summary:** the package lines for `internal/lock` ("shared file locking, refusing a lock file in a tracked tree") and `internal/lock/oslock` do not mention the holder record or the clause that names it, which both packages now offer.

**Tool calls (2)**
1. A grep of contracts, plugins, docs, `internal` and `pattern` for the changed messages and for statements about lock contents. My context held no search of the specs and stencils.
2. A read of `hubforge`'s fingerprint, the tests' tree snapshots, and `emptyScratch` and `takeLock` in `cleanup.go`. My context lacked whether they read lock files' content or mtime.

I created no throwaway repository.
