```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function, branch and error path the diff adds or changes.

**Cases I ran**

1. `removeRunDirectory`, denied branch (`internal/lymtemp/sweep.go:131-136`).
   - Correct: `r.remove` returns an EACCES `PathError` from inside `stores/neve`, the `Lstat` shows the path still exists, and `removeDenied` is set. `errors.Is(err, fs.ErrPermission)` holds because `syscall.Errno` maps both EACCES and EPERM to it. The remover runs and returns nil, so the function returns nil and the directory becomes a candidate.
   - Correct when the remover fails: the result is `errors.Join(err, deniedErr)`, which reports both. The directory and, for a session directory, its owner file stay for the next sweep. Nothing is left inconsistent.
   - Correct when `removeDenied` is nil (the plain `Sweep` every process runs): the code falls through to the old symptom check, so behaviour is unchanged.
   - Correct for EIO: not a permission error and not the symptom, so it is returned after one attempt and the remover is never called.
   - Correct when a concurrent sweeper removes the directory between the failed remove and the `Lstat`: `ErrNotExist` counts as removed before the denied branch is reached.
   - Correct when the denial is on the first attempt and the deadline is still zero: the denied branch returns before any retry, so no time budget is used.
2. `removeSessionDirectory` reaching the denied branch through `removeRunDirectory` (`internal/lymtemp/session.go:144-149`).
   - Correct: once the remover succeeds, the owner file is removed. Only a dead session directory reaches it.
3. `Root.SweepRemovingDenied` (`sweep.go:109-113`).
   - Correct with a nil remover: it behaves like `Sweep`.
   - Correct with a non-nil remover: the struct copy shares `path`, `now`, `remove`, `retryNow` and `sleep`, and `Root` holds no lock, so the copy is safe. The receiver keeps `removeDenied` nil.
   - Correct with `apply=false`: no remover is called and no process is spawned.
4. `removeSubordinateTree`, Linux (`internal/cleanupcli/subordinatetree_linux.go:22-31`).
   - Correct when `unshare` is missing: the exec "not found" error is wrapped and returned.
   - Correct when the user has no `/etc/subuid` entry: `unshare` exits non-zero, and the error carries its stderr.
   - Correct when `rm` fails partway: `unshare` passes on `rm`'s exit status.
   - Correct when ctx is cancelled: `CommandContext` kills the process and an error is returned.
   - Correct when the path has already vanished: `rm -rf` exits 0, so it returns nil.
   - Correct when the tree holds a symlink: `rm` does not follow it.
   - Correct for a nil ctx: cannot happen, because `segmentsOver` already hands the same ctx to `buildcache.Trim` and cobra's `ExecuteC` sets a background context.
   - The error text ends in a dangling `": "` when the output is empty. That is cosmetic, so I did not raise it.
5. `removeSubordinateTree`, non-Linux (`internal/cleanupcli/subordinatetree_other.go:13`).
   - Correct off Windows: the denial is reported joined with `ErrUnsupported`.
   - Wrong on Windows: see finding 1.
6. `sweepUserTemp` and `tempSweep` (`internal/cleanupcli/segments.go:79-86,178`).
   - Correct: the ctx is threaded through, a `ProcessRoot` error is returned unchanged, and the closure captures the cobra ctx.
7. `sweep_test.go`, the new rows (`internal/lymtemp/sweep_test.go:311-356`).
   - Correct: I traced all three rows. EACCES leads to removal. EPERM with a remover error gives one failure that carries both errors (`errors.Is` on the `Join` finds EPERM through the `PathError`). EIO never hands the path to the remover: a nil `handed` and a nil `wantHanded` both print as `[]`.
8. `TestRemoveSubordinateTreeRemovesATreeTheUserCannot` (`internal/cleanupcli/subordinatetree_linux_test.go:16-40`).
   - Correct on a host with subordinate ids: `mkdir -p`, run as the namespace root, leaves `rdead` and `stores` owned by the user. `os.RemoveAll` fails with EACCES when it opens `neve` and leaves `tree` in place. The removal under test then removes it. The cleanup is registered after `t.TempDir`, so it runs first.
   - Partial setup failure is a narrow gap: see finding 3.

**Findings**

1. LOW, consistency, `internal/cleanupcli/subordinatetree_other.go:13`.
   On Windows, a dead run directory whose removal fails with ERROR_ACCESS_DENIED now goes to the non-Linux remover. Go maps that error to `fs.ErrPermission`, and a file another process still holds open can cause it. The failure the user sees changes from the access denial alone to the denial joined with "unsupported operation". That wording suggests the sweep tried an unsupported action rather than hit an ordinary denial. Evidence: `sweep.go:131-133` hands any `fs.ErrPermission` to the remover, and `subordinatetree_other.go:13-15` returns `errors.ErrUnsupported`.

2. NIT, design, `internal/cleanupcli/subordinatetree_linux.go:28`.
   When `unshare` or `rm` prints nothing, the message ends in `": "` with nothing after it. Evidence: `fmt.Errorf("remove %s as a user namespace's root: %w: %s", path, err, bytes.TrimSpace(out))`.

3. NIT, design, `internal/cleanupcli/subordinatetree_linux_test.go:23-30`.
   The namespace cleanup is registered only after the setup script succeeds. If the script fails after `chown -R 1:1` (at `chmod`), the test skips and leaves a subordinate-id tree. `t.TempDir`'s own `RemoveAll` then fails on it, which marks the test failed and leaves the exact leftover this change exists to clear. Registering the cleanup before the script closes the gap. Evidence: the `t.Skipf` at line 25 comes before the `t.Cleanup` at lines 28-30.

Tool calls: none. Everything traced above was already in my inherited context.
