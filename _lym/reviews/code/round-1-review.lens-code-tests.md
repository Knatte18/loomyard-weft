```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **`Restrict` closes a writable inherited descriptor above stderr that lacks close-on-exec.** Breaking this lets an area process write outside its grants.
   - Pinned by `TestRestrictLeavesNoInheritedDescriptorWritable` (tier 1, `internal/areaengine/restrict_linux_test.go:149-175`). The child must answer `EBADF`, and the commit says the old code answered `ok`.
   - Also pinned at the area level by the new assertion in `TestArea/StartBootsAServerInsideTheDomain` (tier 2, `internal/areacli/area_test.go:511-527,577-585`), which the entry asks for.
2. **The descriptor is closed, not only marked close-on-exec.** This is the summary's design decision: the launcher runs inside the area, so a mark alone would leave the launcher holding the descriptor.
   - Pinned by the same tier 1 test. With only a mark, `unix.Write(3)` in the restricted child would succeed and print `ok`, and the test would fail.
3. **`Restrict` keeps the close-on-exec descriptors the launcher still needs.** The main one is its supervisor socket, which `net.FileConn` dups close-on-exec (`internal/areacli/inside.go:200-205`). Closing it would break every area start.
   - Pinned by `TestArea`'s whole flow. The boot call at `area_test.go:533` and every pane probe after it go through the launcher's socket.
4. **The attach client goes through the same `Restrict`.** It is the same function, so items 1–2 cover it. Nothing beyond that is critical here.

**Narrow tests a broad test could hold:** none.
- `TestRestrictLeavesNoInheritedDescriptorWritable` tests the behaviour at the lowest tier its real module runs in, which `PATTERN-test-speed` requires ("A behavior is tested at the lowest tier its real modules run in").
- The `TestArea` assertion is an assertion added to an existing broad test, not a new test, and the entry asks for it.
- Neither duplicates the other's tier, so I raise no redundancy finding.

**Findings**

- **LOW · design · `internal/areacli/area_test.go:577-585`.** The area-level check has no positive control that the carried descriptor reached the start chain, so it would pass silently if the descriptor never arrived.
  - It asserts only that no process inside the area holds `carried`.
  - Today the chain passes the descriptor on: `proc.Detach` only sets `Setsid` (`internal/proc/proc_linux.go:348-350`), and no code in `internal/` or `cmd/` calls `close_range`. So the assertion bites now.
  - But if a later start-chain change drops descriptors before the supervisor, the assertion becomes vacuous, and the area-level check the entry asked for proves nothing, with no failure to show it.
  - Errors are also ignored: `descriptors, _ :=` and `target, _ := os.Readlink`, so an unreadable `/proc/&lt;pid&gt;/fd` passes as clean.
  - Fix: also assert that the supervisor, which is outside the area and never restricted, holds `carried` open. That proves the descriptor travelled up to the area boundary.

Tool calls:
1. `grep` of `proc.Detach` and of any `close_range` / `CloseRange` use. My context did not show whether the start chain closes inherited descriptors, which decides whether the `TestArea` assertion is vacuous.

I created no throwaway repositories.
