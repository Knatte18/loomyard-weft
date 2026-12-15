```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1, F4, F5, F6, F7, F2).

**Finding 1 — MEDIUM.** The F1 proposal still lets a record count after its hub is gone.
- Changed text: `pairedFarmDestination` in `internal/gatecli/farmmachine.go`, the condition `record.SSH != "" && len(record.Packages) > 0`.
- Summary: `Packages` can hold hubs whose path no longer exists, so a stale record keeps its destination and the "2 farm machines" refusal comes back.
- Case:
  1. Hub A and hub B pair with fe80, and hub A then moves to septim.
  2. Hub A's directory is deleted, for example when the worktree is removed.
  3. Septim's record keeps `Packages[hubA]`, because `writeFarmMachineSetup` drops missing hub paths only from the record it is writing (`farmmachine.go:114-118`).
  4. Fe80 lists hub B, so both records count.
  5. `joinFarmInBackground` sees no paired machine, and `pair` without `--ssh` is refused.
  6. The refusal's way forward is `pair --ssh <destination>`, which never touches septim's record, so it cannot clear the refusal.
- This is the F1 defect again, reached through a deleted hub instead of a moved one.
- The proposal's own premise says it "reads only states a writer produces", but a record listing only a deleted hub is such a state.
- A fix that holds: count a record only when at least one path in `Packages` still exists, for example `os.Stat` on each key.

**Finding 2 — LOW.** The F4 lock runs on every gate call, including calls where no pairing is due.
- Changed text: `joinFarmInBackground` in `internal/gatecli/farmssh.go`, the new `os.MkdirAll(farmDir)` and `lock.AcquireWriteLock(join.lock)` placed before the `JoinDue` check.
- Summary: the proposal puts a filesystem write on the common path. Before, a call that was not due returned `nil` with no write.
- Case:
  - A call in a read-only or sandboxed filesystem now fails at the lock file or the `MkdirAll` on every call.
  - The caller turns that into a warning (`internal/gatecli/run.go:235-237`), so the call goes on.
  - The result is a spurious warning on each call, and gate calls serialise on the lock.
- A lighter variant of the proposal takes the lock only when `JoinDue` is true, then re-reads the stamp under the lock.

F5, F6, F7 and F2 raise no finding.

Tool calls:
1. `grep joinFarmInBackground` over `internal`: to find its callers, which my context lacked.
2. `Read internal/gatecli/run.go:222-247`: to see how the caller treats an error from `joinFarmInBackground`.

No throwaway repositories created.
