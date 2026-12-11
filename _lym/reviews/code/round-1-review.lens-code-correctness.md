```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff changes through a concrete case.

**Cases run**

- **`holdCaptureMarker`, marker directory missing:** `MkdirAll` creates `.lym/drift`, then `lock.AcquireReadLock` opens the file with create and takes `flock(LOCK_SH)`, which returns a non-nil lock. Correct.
- **`holdCaptureMarker`, `MkdirAll` fails (parent is a file or unwritable):** it returns a wrapped error naming the directory and takes no lock. Correct.
- **`holdCaptureMarker`, `AcquireReadLock` fails (the tracked-tree refusal or a flock error):** it returns `nil` and the error, and the callers return before `defer marker.Release()`, so `Release` never runs on a nil lock. Correct.
- **`holdCaptureMarker` against a concurrent `ProbeLock`:** the probe takes `LOCK_EX|LOCK_NB` and releases at once, so the capture's blocking `LOCK_SH` waits only for that instant. gofrs/flock uses `syscall.Flock` on Unix (`flock_unix.go:39,57,151`). flock locks belong to the open file description, not the process, so an in-process probe on its own fd still conflicts with a shared holder; the in-process test assertions therefore check real behaviour. No other production site takes the marker exclusive or blocking. Correct.
- **Two concurrent captures, one finishing first:** each holds `LOCK_SH` on its own fd. When one releases, the other's shared lock remains, so a probe still reads held. Correct.
- **`RunCapture` with the `{skip_file}` command:** it is refused before the marker is taken and returns without a lock or record. Correct.
- **`RunCapture`, marker taken, then `acquireSlot` fails (`Limits` error, `WriteWait` error, or ctx cancelled while it waits):** the function returns the error, and the deferred `marker.Release()` frees the marker. The wait record is removed inside `acquireSlot`. Correct.
- **`RunCapture` with an `InheritedSlot` the pool reports held:** the marker is held across a slot "wait" that does not happen, then through the lock and the run, and is released at return. Correct.
- **`RunCapture`, capture lock not taken within `LockRetry`, or `Check` refuses:** the deferred releases run in LIFO order (lock, then slot, then marker), and no record is written. Correct.
- **`RunCapture`, the process dies while it holds the marker:** the kernel closes the fd and the flock goes with it, so no stale marker is left and a later `Active` reads false. Correct.
- **`RunCapture`, normal end with `OnEnd`:** `OnEnd` runs under the lock while the marker is held, then all three are released. The test's `Active() == false` check after `&lt;-done` is sound, because the defers finish before `done &lt;- rec`. Correct.
- **`CaptureCurrent` with the `{skip_file}` command:** it returns a result that did not pass, before the marker. The fresh directory created earlier stays, as it did before the change. Correct.
- **`CaptureCurrent`, marker error:** it returns `result` and the error, leaving the created current directory behind. The same was already true of an `acquireSlot` error before the diff, so this is not new. Correct.
- **`CaptureCurrent`, ctx cancelled during `acquireCaptureLockWaiting`:** the defers release the slot and then the marker. Correct.
- **`Active`, marker file missing (no capture ever ran):** `ProbeLock` stats the path, gets `ErrNotExist`, returns false and creates nothing, so the loop goes on to the capture lock and then the compare marker. Correct.
- **`Active`, marker present and free:** the probe takes it and releases it, returning false, and the loop continues. Correct.
- **`Active`, marker held shared by a queued capture:** the probe is not taken, `Active` returns true and stops early. Correct.
- **`Active` while another reader's probe holds the marker exclusive at that instant:** it reads true for that instant. Every lock `Active` probes already has this race, and a false "active" only delays the idle timer. Not a defect.
- **`NewPaths`:** `CaptureMarker` lands under `.lym/drift/` with a name distinct from `capture.lock` and `compare.lock`. Correct.
- **New test assertions:** in `TestCaptureCurrent`, the inside-gate capture has returned and the gate lease is not a drift lock, so the only drift lock left is the queued capture's marker; `Active` can read true only through it. In `TestRunCapture`, the capture lock is asserted free just before `Active` is asserted true, so the true reading comes from the marker. Correct.

**Findings**

None.

**Tool calls**

1. I read the gofrs/flock module's `flock_unix.go` lock primitive to confirm it uses `flock(2)` rather than `fcntl`, which settles whether an in-process probe conflicts with a shared holder on another fd. My context held only the `internal/lock` wrapper, not the library.

I created no throwaway repositories.
