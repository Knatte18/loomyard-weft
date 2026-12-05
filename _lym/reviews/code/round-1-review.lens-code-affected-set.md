```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything outside the touched lines that it forces, and say whether the diff covers it.

**Per change, the set found:**

1. **New field `areaRig.detached` (area_test.go:65).**
   - `newAreaRig` (area_test.go:91–98) and the `second := &areaRig{...}` literal (area_test.go:1336–1340) both leave it at zero. Each rig counts from 1. Covered.
   - No other `areaRig{` literal exists. The grep found area_test.go as the only Go file naming `areaRig{` or `detachFromPane`. Covered.

2. **New helper `detachFromPane` and its file stem `probe/detached<N>`.**
   - It shares `probe/` with `detachInto(t, "detached", …)` at area_test.go:1275–1277, which writes `detached.sh/.env/.bus/.pid/.go`. The helper's names carry a number (`detached1.sh`, `detached1.left`), so they cannot collide. Covered.
   - It also shares `probe/` with `pane`'s `pane<N>.*` files (area_test.go:155), whose counter is separate. No collision. Covered.
   - The `second` rig writes under `rig.other.hub.Path`, a different directory from the first rig's, so the two `detached1` stems are distinct. Covered.
   - `writeFile` creates the parent directory (cli_test.go:144–146), so `probe/` exists for every caller, the second rig's survivor caller included. Covered.

3. **The five pane starts moved to the helper (area_test.go:948, 970, 1017, 1101, 1370).**
   - The `one(t, "beam dobby", prime)` readers (area_test.go:949, 1019) match the command line. With `exec`, the process is lym with the same argv that `setsid lym …` had before. Covered.
   - The reboot script's `.status`/`.out` readers (area_test.go:973–981), the fill's `.out` reader (1102–1108) and the survivor's `.answers` reader (1377–1383) read files the scripts write themselves. The `> /dev/null 2>&1` now applies to the setsid shell, which the exec'd command inherits, so behaviour is the same as before. Covered.
   - The comment at area_test.go:969, "The script leaves the pane's session, so it outlives the server it was started from.", is still true. Covered.
   - The only remaining `setsid … &` in the package is inside `detachInto`'s body (area_test.go:1276). That start is not one of the pane starts the helper replaces. Calling it a deliberate exclusion rests on the change description, so it is noted here and left to the code-correctness lens and the handler.

4. **Docs, stencils and rule documents.**
   - A grep of `pattern/`, `PATTERN.md`, `docs/` and `_bolt` for `setsid`, `detachFromPane` and "pane's session" found only research reports about unrelated creel or codex work. No document describes this test's detach mechanics. Covered.
   - Rules: `PATTERN-test-only-code` holds, since the helper is in a `_test.go` file. `PATTERN-daemon-wakeups` covers production unbounded waits, not a test pane loop. No declared PATTERN changes exist to check. Nothing breached.

5. **Commit messages and departures (e5cf2b93a).**
   - There is no `Pattern-Departure:` trailer, and none is needed.
   - The `Root-Cause:` trailer names the defect the diff touches: the pane's session leader exits while the `setsid … &` child is still in its process group.
   - The commit message names four kinds of process for five sites; the two dobby sites are one kind. The change description's "five `setsid ... &` pane starts" matches the five call sites in the diff. Covered.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
- One grep over `pattern/`, `PATTERN.md`, `docs/`, `_bolt` and the Go tree for `setsid`, `detachFromPane`, "pane's session" and `areaRig{`. My context showed only `internal/areacli`, not the repository's docs or other Go files.
