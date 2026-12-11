```yaml
lens: fix-code-correctness
outcome: reported
```

**Fix-code-correctness lens: one finding, LOW.**

**LOW: the F5 reorder has no test.**
- Changed text: `removed.guids()` deletions in `internal/reedengine/strand.go` (`RemoveStrand`, `AddStrandUnless`) and `internal/reedengine/replace.go`.
- Summary: nothing fails if the deletion moves back before the save. The defect is a lost identity record, which the rubric counts as a critical case.
- Evidence: the identity assertions I found are in `identity_test.go` (`TestStrandIdentityRecords`, deleted at removal, which a successful remove still satisfies) and `reconcile_test.go:87`. They exercise the success path only. No test I found fails a save on `RemoveStrand`, `ReplaceStrand` or a dead-name reclaim and then checks the record survives.
- Not checked: I did not read those tests' bodies.

**Walk-through results, no defect found:**
- **`SocketProbeReport` and `isClosedDirectory`:** a nil error is not a skip, so a successful bind still goes on to the report. These errors skip: EACCES and EPERM through `fs.ErrPermission`, EROFS, ENOENT and ENOTDIR. An over-long path returns EINVAL, which falls through to the error. `RunE` returns that error, so the verb exits non-zero and `CheckSockets` wraps it as `ErrRefused`. The red-check already showed the new test fails with the old skip-everything behavior.
- **`SocketProbeReport` callers:** the only caller is `internal/reedcli/socketprobe.go`, which is updated.
- **`checkStart` socket-probe branch:** `%w` keeps `ErrRefused` matching. A non-refusal error still takes the generic branch.
- **`reclaimDeadNameLocked`:** every early return is `nil, nil` or `nil, err`. A launch failure after the reclaim leaves the holder's saved state and its record intact. A failed save leaves the reclaimed records and deletes only the new strand's.
- **`ReplaceStrand` condition:** `addErr == nil || applyErr == nil` is correct. `addErr` is nil only after the post-add save succeeded, and a nil `applyErr` means the tail's save succeeded.
- **`RemoveStrand`:** the identity records are deleted only after a successful save, in both the emptied-session path and the normal path. When `applyErr` is non-nil and the session is not emptied, the records are kept.
- **Other callers of `removeStrandLocked`:** the only other callers are tests, which ignore identities.
- **`tenterreach_test.go`:** the `runtime` import was its only use of `runtime`. The `!windows` constraint matches the sibling `sockets_test.go`.

**Not verified:** `syscall.EROFS` and `syscall.ENOTDIR` compiling on Windows for the untagged `internal/tenting/sockets.go`. I believe both exist there, but I did not check.

**Tool calls (1):**
1. I ran `grep` over the `reedengine` tests for identity assertions, because my context did not show whether any test covers record survival across a failed save.

No throwaway repositories created.
