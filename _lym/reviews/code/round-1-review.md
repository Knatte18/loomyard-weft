---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/tenterreach_test.go:29
    summary: TestTentReach skips on Windows inside its body, which PATTERN-test-speed's No test skips by design rule forbids for a new test file
    fix: "In internal/shuttleengine/tenterreach_test.go, add the build constraint line `//go:build !windows` followed by a blank line above the file comment, as internal/tenting/sockets_test.go does. Delete the `if runtime.GOOS == \"windows\" { t.Skip(...) }` block in TestTentReach, and drop the then-unused `runtime` import. No other line of the test changes."
    origin: handler
  - id: F2
    severity: LOW
    class: design
    location: internal/tenting/sockets.go#SocketProbeReport
    summary: the probe counts every bind error as no reach, so a bind that fails only because the path is over the sun_path limit silently passes a tent that holds a socket grant on that directory
    fix: "Change SocketProbeReport to return (string, error). In the bind loop, skip a net.Listen error only when errors.Is matches fs.ErrPermission, syscall.EROFS, fs.ErrNotExist or syscall.ENOTDIR (a closed, read-only or missing directory). Return any other error, naming the directory, such as an over-long path's EINVAL. In internal/reedcli/socketprobe.go, return that error from RunE so the verb exits non-zero, which CheckSockets already reports as an error matching ErrRefused. Update the doc comment of SocketProbeReport to state this. Unverified: the exact errno Go returns on Linux for an over-long unix socket path. Check it with a row in TestConfinement_CheckSockets that binds in a directory whose path plus the bound name passes 107 bytes and expects an error."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: consistency
    location: internal/shuttleengine/tenter.go#checkStart
    summary: a non-zero exit of the socket probe verb is reported as a shell exit and given the approve-the-config way forward, which points the operator at the wrong fix
    fix: "In checkStart, on the seams.reachSockets error that matches tenting.ErrRefused, return an error of its own instead of refusedStart. The error should say the socket probe inside tenter failed, wrap err and name stopped. Its way forward should be to run `lym reed tent-socket-probe` from the same directory under the hub's tenter, fix what it names, and start again. A tenter refusal of a config not approved has already been caught by the first check start. In internal/tenting/tenting.go checkOf, change the non-refusal text from \"the start's shell exited %d\" to \"the start's program exited %d\", since runCheck now also runs the lym probe verb."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: consistency
    location: internal/shuttleengine/doc.go:68
    summary: the package doc's account of the check start still lists only the old guarded paths and only the launch refusal, and omits the new directories, the socket check and the revival and code-run refusals
    fix: "In internal/shuttleengine/doc.go, extend the check-start paragraph (lines 68-80). Name the strand identity and broker run directories under lym's per-user state directory, the user's tmux socket directories, reed's socket directory and, in a hub that records a shortname, creel's hub socket directory. Add a sentence saying that a check start made outside every tent then runs a second start: it connects to a canary socket in each tmux socket directory, to each socket listed there and to reed's server socket, and binds a socket in each guarded socket and state directory. Say that a start that reaches any is refused, naming it and the grants file to narrow. State that a revival and a code run resolved outside a tent are checked and refused the same way, and that one resolved inside a tent makes no such check. In the restart paragraph (lines 89-91), add a socket the session could reach beside the guarded path."
    origin: lens:code-affected-set
  - id: F5
    severity: LOW
    class: design
    location: internal/reedengine/strand.go:506
    summary: removeStrandLocked deletes the identity records before any save persists the removal, so a failed save or a failed add after a dead-name reclaim leaves a saved strand with no record, which nothing later recreates
    fix: "Move `e.deleteStrandIdentitiesLocked(toRemove)` out of removeStrandLocked. Have removeStrandLocked return the removed GUIDs, then call deleteStrandIdentitiesLocked in each caller only after the SaveState that persists the removal has succeeded. For reclaimDeadNameLocked that is the add's own save in AddStrandUnless (strand.go:666), so carry the reclaimed GUIDs to it. The other callers are strand.go:892, in the removal verb, and replace.go:63, in ReplaceStrand: delete each one's records after its own successful save. Update removeStrandLocked's doc comment and the reedengine doc.go sentence on removal. Unverified: where each of those two callers saves; read each caller's save before moving the call."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:86
    summary: the blast radius names sessions, but the change also gates every code-run confinement outside a tent, which every gate run on a tenting hub resolves, so a wrong refusal stops gate runs and landings too
    fix: "In _lym/landing/summary.md, in the `## Merge danger` section, replace the line `**Blast radius:** sessions` with `**Blast radius:** tenting`. Leave the `**Door:** two-way` line as it is."
    origin: handler
---

### [BLOCKING] TestTentReach skips by design on Windows

**Location:** `internal/shuttleengine/tenterreach_test.go:29`
**Issue:** The new file compiles on every OS, and its one test calls `t.Skip` on Windows from inside its body.
The background of `PATTERN-test-speed` (No test skips by design) says a test that means something on one OS alone sits in a file only that OS compiles, through a `!windows` build constraint, so that a skip in a gate log always names a missing prerequisite.
The sibling `internal/tenting/sockets_test.go`, added in the same diff, already carries `//go:build !windows`.
The older tests in `tenter_test.go` skip the same way, but that is the existing state of those tests; this new file adds one more violation.
The constraint section makes every violation of a listed constraint BLOCKING.

### [LOW] A bind refused for path length passes as no reach

**Location:** `internal/tenting/sockets.go#SocketProbeReport`
**Issue:** The bind loop treats every `net.Listen` error as "cannot bind" (`sockets.go:193-200`).
Some guarded directories are checked only by bind: the identity, broker and creel directories.
If such a directory's path plus `.tenter-bind-` and 8 characters passes the 107-byte `sun_path` limit, the bind fails whatever the policy grants.
A tent with a socket grant there then passes the check without anyone seeing it.
Canary creation fails loudly on the same condition (`listenCanary`), so the two halves of the check disagree.

### [LOW] Probe failure reported as a shell exit with the approve way forward

**Location:** `internal/shuttleengine/tenter.go#checkStart`
**Issue:** `runCheck` now also runs the `lym` probe verb.
A non-zero exit of that verb goes through `checkOf`, which reports "the start's shell exited N" (`tenting.go:956-960`).
`checkStart` then wraps it in `refusedStart` (`tenter.go:189-190`), whose way forward is approving the config.
Examples of such an exit are a failing root pre-run inside the tent or a verb error.
The config was already approved, since the first check start passed, so the message points at the wrong fix.
This merges the affected-set lens's F3 and the correctness lens's finding 4.

### [LOW] shuttleengine package doc does not describe the new check

**Location:** `internal/shuttleengine/doc.go:68`
**Issue:** `doc.go:68-80` lists the paths the check start probes and says a writable one fails the launch.
The diff adds the identity, broker, tmux, reed and creel directories (`tenterreach.go` `tentGuards`).
It adds the connect and bind socket check (`tenter.go:185-197`), and it refuses revivals and code runs the same way.
None of these reach the package doc, and the restart paragraph at `:89-91` still names only a writable guarded path.

### [LOW] Identity records deleted before the removal is saved

**Location:** `internal/reedengine/strand.go:506`
**Issue:** `removeStrandLocked` deletes the records of `toRemove` in memory-only state, before any `SaveState`.
A dead-name reclaim (`strand.go:283-291`) removes the holder and relies on the add's later save.
If the launch or `persist strand` then fails, `reed.json` on disk still holds the holder, but its identity record is gone.
D2 creates records only at add, so no resume or relaunch restores it, and the strand stays unplaced until it is removed and added again.
Launch scripts follow the same order today, but a missing script is rewritten at the next launch, while a missing record is not.

### [LOW] Blast radius understates what the change can break

**Location:** `_lym/landing/summary.md:86`
**Issue:** `codeRunConfinement` now runs the write probe and the socket check for every confinement resolved outside a tent.
`internal/gatecli/tenting.go:46` resolves one for every gate run on a hub with tenting on.
So a wrong refusal, or a probe that fails, stops host-side gate runs, Finalize and adopt checks, as well as sessions and revivals.
`sessions` names only one of those; `tenting` covers every tenter start the change gates.

## Rejected

- Correctness lens finding 2 (a rebirth clears only the booting anchor's records): D2's broker accepts a binding only when the pane id and the live pane's pid both match. Each worktree's engine also clears its own records when it first sees the rebirth (`generation.go:153`). The anchor layout it rests on is the departure the trailer justifies, so there is nothing to fix in this diff.
- Affected-set lens F2 (reedcli doc does not list `tent-socket-probe`): `reedcli/doc.go` mentions `arm-window` and `place-window` while describing the window verbs; it is no list of hidden verbs. The probe's purpose is documented at the verb and in `cli.go`'s header.
- Scope lens finding (the `docs/research/run-time-savings-study.md` link fix): the link was already broken at the base, and the scope lens confirmed its target exists only at the new path. The fix sits in its own commit, and reverting it would put a broken link back. It removes a defect and adds no behaviour.
- The `<anchor hash>/<guid>` layout in place of the record's `<socket key>/<guid>`: the `Pattern-Departure: PATTERN-lym-files` trailer on abe22f33 holds. `pattern/PATTERN-lym-files.md:87-90` requires one directory per anchor for a worktree's state a confined session must not reach, which forbids the record's layout. The record's note that the trailer no longer applies concerns the different, earlier constraint on placing that state under the user state directory.
