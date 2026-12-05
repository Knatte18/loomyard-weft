---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/areacli/area_test.go:577
    summary: The area-level check that no process inside the area holds the carried file has no positive control and drops its read errors, so it passes vacuously if the descriptor never reaches the start chain or its link cannot be read.
    fix: "In `TestArea`'s `StartBootsAServerInsideTheDomain` (internal/areacli/area_test.go), resolve the expected link target once with `filepath.EvalSymlinks(carried)` after the start, and compare every `os.Readlink` result against that resolved path. Before the descendants loop, read `/proc/<supervisor>/fd/*` for the `supervisor` pid the subtest already holds (`rig.supervisorPID(t)`, line 565) and `t.Errorf` unless one of its links equals the resolved path, so the test proves the descriptor reached the area's boundary; the supervisor runs outside the area, is never restricted, and `spawnSupervisor` (internal/areacli/start.go:259-265) passes the inherited fd 5 to it. In the inside-the-area loop, report a `os.Readlink` error other than `os.ErrNotExist` (a descriptor closed between the glob and the read) with `t.Errorf` instead of discarding it. Unverified: that the strengthened check still fails once `closeInheritedDescriptors` is removed from `Restrict`; it needs a tier-2 run of `TestArea` in ./internal/areacli on a host with Landlock ABI 9 and the user bus."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/areaengine/doc.go:31
    summary: The package doc says nothing opened outside the area crosses into it but standard input, output and error, and docs/overview.md says no descriptor opened outside the area carries its rights in, yet the launcher keeps its close-on-exec supervisor socket, opened by the supervisor outside the area, past the restriction.
    fix: "In internal/areaengine/doc.go replace the line `// So nothing opened outside the area crosses into it but standard input, output and error.` with `// So nothing opened outside the area crosses into it but standard input, output and error, and the launcher's socket to its supervisor.` In docs/overview.md (lines 1071-1072) replace `so no descriptor opened outside the area carries its rights in.` with `so no descriptor opened outside the area carries its rights in but its standard streams and the launcher's socket to its supervisor.`"
---

## Holistic review

The review range is `git diff 8406f56d1..HEAD`: commits 83b2608bf and 66fe7054d, no merges.

Against the amended entry:

- The descriptor half is built: `Restrict` closes every inherited non-close-on-exec descriptor above standard error before no_new_privs, and both callers survive it.
  - The launcher's socket is a close-on-exec dup made by `net.FileConn` after fd 3 is closed (`internal/areacli/inside.go:200-205`).
  - The attach client's supervisor connection is closed by `enterAttachScope`'s defer before `Restrict` (`internal/areacli/attach.go:300`).
  - The logger holds no descriptor across the call: `areaengine.Env` drops `LYM_LOG_FILE`, and the durable sink opens per write (`internal/logger/sink.go:283`).
- The rule is stated in `internal/areaengine/doc.go` and `docs/overview.md`; F2 narrows an overclaim in both.
- The test the entry asks for is an assertion in `TestArea`; F1 hardens it against a vacuous pass.
- The Go telemetry half is dropped as the parent's added entry asks: the diff sets no `GOTELEMETRY`, and the trials report's preamble and the research index record trial 4's outcome, matching the commit body.
- The `Root-Cause:` trailer on 83b2608bf names the defect the fix removes.
- `closeInheritedDescriptors` iterates a snapshot of `/proc/self/fd`; the listing's own descriptor answers EBADF and is skipped, and a number reused concurrently is close-on-exec and skipped. `HostProcRoot` is the constant `/proc`.
- `TestRestrictLeavesNoInheritedDescriptorWritable` is not redundant with `TestArea`: it tests `Restrict` at tier 1, the lowest tier its module runs in, while `TestArea` is tier 2.

Substrate: `lym gate test --tier 1 ./internal/areaengine` ran `TestRestrictLeavesNoInheritedDescriptorWritable` on the farm host, which answers Landlock ABI 3, so the test skipped there by its kernel prerequisite and its pass was not observed in this round.

### [LOW] TestArea's carried-descriptor check can pass vacuously

**Location:** internal/areacli/area_test.go:577

**Issue:** The check only asserts absence: it discards `filepath.Glob` and `os.Readlink` errors and compares the raw `carried` path against the kernel's resolved link. Nothing asserts that the descriptor reached the supervisor, so a start chain that dropped fd 5, an unreadable fd directory or a symlinked temp path would all read as a pass. Both the correctness and tests lenses raised it; merged here.

### [LOW] The design statement overclaims what crosses into the area

**Location:** internal/areaengine/doc.go:31

**Issue:** The launcher, which runs inside the area, keeps the supervisor socket the supervisor created outside it (`internal/areaengine/supervisor_linux.go:135-152`); the change description's own design note concedes the launcher keeps its close-on-exec descriptors. The doc and overview sentences state an absolute that the code does not hold.

## Rejected

None.
