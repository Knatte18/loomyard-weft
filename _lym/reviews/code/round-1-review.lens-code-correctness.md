```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the changed lock code and its refusals.

**List: function or branch, case run, result**

| Function or branch | Case run | Result |
|---|---|---|
| `AcquireWrite` / `TryAcquireWrite` / `AcquireWriteWithin` | free path, regular file, Linux | correct |
| same | lock held, or wait expired | correct: returns before recording |
| `recordHolderAt` | lock path is a symlink to another file | **wrong** (F1) |
| `recordHolderAt` | path replaced between the take and the open | **wrong** (F2) |
| `recordHolderAt` | path removed since the take, or file not writable | correct: nil record, lock kept |
| `recordHolderAt` | Windows, lock held on byte 0 | **wrong**: never records (F3) |
| `writeHolder` | truncate succeeds, write fails | acceptable: the leftover does not decode, so no holder is named |
| `holderCommand` | empty argv, control characters, exactly 200 runes, 201 runes, invalid UTF-8 | correct |
| `holderCommand` | `lym creel post x "<body>"` | contradicts its stated purpose (F6) |
| `Release` | record set, then a second call | correct: record is nil and `Unlock` does nothing |
| `Release` | truncate fails | acceptable: the next exclusive holder overwrites |
| `LockFile` (Linux) | taken; refused with `wait` false; read-only file | correct |
| `LockFile` release | truncate, unlock, close | correct order |
| `LockFile` (other platforms) | any | unchanged refusal |
| `ReadHolder` | absent, empty, partial JSON, pid 0 | correct: false |
| `HolderNote` | live holder in the same pid namespace | correct |
| `HolderNote` | holder inside a tent, reader on the host | **wrong** (F4) |
| `HolderNote` | killed exclusive holder, pid reused, shared holder now | **wrong** (F5) |
| `HolderNote` | lock released between the timeout and the read | imprecise: says "held by a process that recorded no holder" of a free lock (F5) |
| Seven refusals (`Renderer.read`, `saveLocked`, `appendLocking`, `acquireBoardWriteLock`, `renewLoginUnderLock`, `Check`, `stopOrch`) | wait runs out | correct: right lock path, `%w` operands keep their order, `ErrPushLockBusy` and `ErrCheckTimedOut` still wrapped |

**Findings**

**F1. BLOCKING, design. `internal/lock/oslock/oslock.go`, `recordHolderAt` (line 154) and `writeHolder` (line 167).**
- Every path-based exclusive acquire now opens the lock path a second time with `os.OpenFile(lockPath, os.O_WRONLY, 0)`, which follows a symlink. It then truncates the file, writes JSON into it, and truncates it again on release.
- Before the diff, gofrs only opened the path `O_CREATE|O_RDONLY` (`flock.go`, `setFh`), so an existing link target kept its content.
- A confined session can write its worktree, its records and most of the Bolt checkout (`internal/tenting/agentpolicy/grants.yaml:129-139`). Host processes take locks there by path, for example `reed.lock` (`internal/reedengine/lock.go:252-253`).
- A session that plants a link at such a path makes the host destroy any file the user can write.
- `pattern/PATTERN-tent-git-writes.md:110` says "The host opens a file the tent can write without following a link, and takes only a regular file."
- Fix: write the record through a no-follow open that also checks the file is the locked one, or keep the record out of the lock file.

**F2. LOW, design. `internal/lock/oslock/oslock.go:154`, and the comment on `Lock.record` (line 41).**
- The record goes into whatever file is at the path after the take, not into the locked inode. If the path is replaced in between, this process overwrites, and at release empties, the record of the new file's holder.
- `internal/reedengine/lock.go` (comment on `opLockCompromisedError`) describes such a replacement as a real case.
- The comment "it clears the record in the file it locked even if the path was replaced" is false for that window.
- Fix: compare the opened file with the locked one through `os.SameFile`. The F1 fix can cover this too.

**F3. MEDIUM, design. `internal/lock/oslock/oslock.go:154-177`, Windows path.**
- gofrs locks byte 0 with `LockFileEx` (`flock_windows.go`, `lock` and `try`: offset 0, length 1). That lock is mandatory for every other handle, including one in the same process.
- `WriteAt(content, 0)` through the second handle therefore fails, `recordHolderAt` returns nil, and no holder is ever recorded on Windows. Every refusal there says "recorded no holder".
- This comes from reading the code and from Windows lock semantics; I did not run it on Windows. The packages do compile for Windows.
- Nothing in the code or the change description states the limit.

**F4. MEDIUM, design. `internal/lock/lock.go:73-82`, with `writeHolder` at `oslock.go:168`.**
- The record holds a bare `os.Getpid()`. A lym process in a tent has a pid of the tent's own namespace, which `internal/fabricengine/doc.go:97` and `internal/hubgeom/hubdaemontent.go:12` confirm.
- A host reader checks that number in its own namespace. It then reports a live holder as "has exited", or names an unrelated process.
- `proc.PIDNamespace` and `proc.PIDInNamespace` exist for this (`internal/proc/proc_linux.go:76-88`).
- `proc.IsAlive` also returns false on a permission error (`proc_linux.go:20-26`), so a small tent pid that matches a root process reads as exited.
- Not verified: which verbs take these locks in-process inside a tent.

**F5. LOW, design. `internal/lock/lock.go:73-82`.**
- The liveness check compares only the pid. After an exclusive holder is killed, its record stays. If its pid is reused while a shared or non-recording holder has the lock, the note names an unrelated process as the holder.
- `proc.StartTime` could tell the two apart, and `runproc` records it already.
- A lock released between the timeout and the read is still described as "held by a process that recorded no holder".

**F6. LOW, consistency. `internal/lock/oslock/oslock.go:60-62`.**
- The comment says the limit keeps a message body out of the refusal. The cut keeps the first 200 runes of the command line, so a short body lands whole and a long one lands in part.
- Fix: correct the comment, or record only the program and its verb.

Outside my lens: each exclusive probe now changes the lock file's modification time. That affects the age check at `internal/battencli/cleanup.go:394,462` and makes the comment at `internal/gateslot/priority.go:228-230` stale.

Tool calls: none. No throwaway repository created.
