```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as written (fix-proposal lens).

1. **MEDIUM. The masks have no size, so they hold RAM outside every bound (F36).**
   - Changed text: D11, "It then mounts an empty tmpfs over each path of one named list, `/run/WSL`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`".
   - Case: a tmpfs mounted without `size=` defaults to half of the VM's RAM. A test that writes to a hard-coded `/tmp` or `/dev/shm` path can fill about 12 GB per masked mount.
   - Why it matters: those mounts sit outside the 16 GB RAM root, the 8192 MB cache bound and the 4096 MB free-space floor. With swap at 0, two such runs can exhaust WSL2's 24 GB.
   - Evidence: D10's own rationale says "`/dev/shm` defaults to half of WSL2's memory", and that is why the server mounts a root of its own size. The new masks repeat that unbounded default once per path.

2. **MEDIUM. Rank-0 tickets have no cleanup, so the local queue counts dead waiters (F40).**
   - Changed text: D15, "Every waiter, `PriorityOther` included, holds a ticket while it waits", read together with the existing "the pool's priority tickets of equal or higher priority, counted as ahead".
   - Case: an Other-priority waiter crashes. Its lock is released, but its rank-0 file stays.
   - Why it matters: `outranked` skips every file whose rank is at or below the asker's before it probes the lock or removes a stale file (`internal/gateslot/priority.go:123`). No waiter ranks below 0, so a rank-0 file is never probed or removed. D15 does not say the chooser counts only tickets whose lock is held, so each dead Other waiter keeps counting as ahead in the local wait, and the chooser leans to the farm.

3. **MEDIUM. The `/mnt/wslg` refusal may stop the farm from ever starting (F36).**
   - Changed text: D9, "It refuses as well when `/proc/mounts` holds a mount at `/mnt/wslg`", and D19's `guiApplications=false`.
   - Case: nothing in the record shows that `guiApplications=false` removes the `/mnt/wslg` mount. If WSL still mounts it, the server refuses every start even on a Septim set up exactly as D19 says, and the operator has no setting left to change.
   - Why it matters: the masks already close the WSLg sockets, so the refusal adds a failure mode for little extra protection. The record's own Evidence marks WSLg's paths as unverified on Septim.

4. **LOW. Resetting the size on a reused root can fail with no stated outcome (F39).**
   - Changed text: D10, "reuses it: it sets the mount's size again with a remount".
   - Case: a re-exec under D7 runs a build whose size constant is smaller than what the reused root already holds. The kernel refuses to shrink a tmpfs below its current usage.
   - Why it matters: D10 does not say whether the start then sweeps first, fails, or continues at the old size. The start's outcome after a self-update is undefined.

Tool calls: none.
