---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/runproc/end.go#quitRecord
    summary: A holder that exits on SIGQUIT has its record pruned, so the EndRecord after it ends nothing and the holder's group and descendants, such as a hung git or ssh child, are left running as orphans; before the diff EndRecord signalled the whole group.
    fix: "In `ender.quitRecord` (internal/runproc/end.go), keep the pre-quit plan of the record: after reading `stats`, build `units := planRecords([]Record{records[at]}, stats, skip)` with `skip := func(p int) bool { return p == callerPID || e.isAncestor(p) }`, the same skip `end` uses. After the SIGQUIT, when `await` reports the leader gone within `endGrace`, read `stats` again and run `e.runUnits(units, fresh)` so the leader's group and the descendants planned before the quit get SIGTERM, then SIGKILL; return the leader plus the ended members, and a `*SurvivorsError` for survivors, as `endProcess` does. Leave the path where the leader outlives the grace as it is, since EndRecord still finds its record then. Update the QuitRecord doc comment (end.go, \"one still running, and the processes below it, are left for EndRecord\"), `internal/runproc/doc.go` (\"that process alone\") and the `QuitRecord` bullet of `pattern/PATTERN-child-processes.md` (\"`EndRecord`, which then ends what is left\") to say that QuitRecord signals the process alone and, once it has exited, ends the group and descendants it left. In `_lym/landing/summary.md` replace the claim that a git child keeps running until `EndRecord` ends it. Add a row to `TestEnd` in internal/runproc/end_test.go, or a sibling table test over the same scripted `world`, where a recorded group leader exits on SIGQUIT while a group member keeps running, and assert the member is signalled; unverified: how `world` wires a quit seam, since `ender.quitProcess` has no fake in end_test.go yet and the fixer adds one."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/holder.go#keepStalledStderr
    summary: The mtime test names as the holder's stacks a file any other writer touched after the quit, such as the takeover pusher's own Warn lines through its stderr sink or a racing holder's truncate, so an empty or stack-less file can be logged as the stacks.
    fix: "In `keepStalledStderr`, drop the modification-time test and `stderrClockSlack`, read the stderr file, and keep it only when its content holds the Go runtime's SIGQUIT dump header `SIGQUIT: quit`; return empty otherwise. Hold the header as one named constant: export it from internal/proc beside `QuitProcess` (for example `proc.QuitDumpHeader`) and switch `sigquitMarker` in internal/websterengine/verifyhang.go to it, so the literal lives once; unverified: that websterengine may import internal/proc under its import rules. Drop the `quitAt` parameter and `quitAt` in `endHolder` once unused, and reword the `endHolder` and `keepStalledStderr` doc comments and the runpusher/doc.go sentence \"It copies a file written since then\" to say the file is kept when it holds the dump. Add a row or assertion to `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` where the holder's standard error does not go to the stderr file and the file holds only other text, asserting no `.stalled.stderr` is written."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/holder.go#lockOrTakeOver
    summary: The kept stacks file is named only when this pusher takes the lock after a clean end; when EndHolder errs or another pusher takes the lock first the dump is kept but no log line names it, against the goal's ask to name it in the takeover's log line.
    fix: "In `lockOrTakeOver`, after `deps.EndHolder` returns, log a Warn naming `stacks` on every path where it is non-empty and this pusher does not return with the lock: before the final `return nil, false, endErr`, add `if stacks != \"\" { logger.Warn(\"runpusher: the stalled pusher holding the lock was sent SIGQUIT, and its goroutine stacks are kept\", \"target\", deps.Key, \"stacks\", stacks, \"error\", endErr) }`. Keep the existing took-over line with its `stacks` attribute."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/runproc/end_test.go#TestEnd
    summary: No test pins QuitRecord's guards, though a wrong one signals a process that is no stalled holder; the caller and ancestor skip, the start-time match, the unlisted pid and a process outliving the grace are each unreached by any test.
    fix: "Add rows over the scripted `world` in internal/runproc/end_test.go, in `TestEnd` or one table test for `quitRecord`, for: a pid equal to callerPID and an ancestor pid (no signal, nil result), a record whose start time differs from the running pid's (no signal), an unlisted pid (no signal), and a leader that ignores SIGQUIT past `endGrace` (signal sent, nil result). Assert the signals `world` recorded and the returned `[]Ended` against literals. Unverified: the shape of `world`'s quit seam, which the fixer adds with F1's row."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runproc/end.go#quitRecord
    summary: A failed SIGQUIT send is only logged at Info and overwritten by the await's result, so the caller's not-sent warning never fires and the function waits out the full grace for nothing.
    fix: "In `quitRecord`, after `err = e.quitProcess(pid)`, return `nil, fmt.Errorf(\"runproc: send SIGQUIT to %d: %w\", pid, err)` when `err != nil && !errors.Is(err, syscall.ESRCH)`, before the `await`; on ESRCH fall through to the await, which sees the process gone. Unverified: whether end.go may import syscall on Windows builds; if not, test the error through a helper in internal/proc."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-child-processes.md:45
    summary: The Rule line now lists QuitRecord as a way processes are ended, but the bullet stating which functions alone end an owner's processes and the Enforcement list still omit it, and runproc/doc.go calls the same list the ways processes are signalled.
    fix: "In pattern/PATTERN-child-processes.md, make the Rule line and the paragraph under it read \"ended or signalled only via\" before the function list; add `QuitRecord` to the bullet \"`End`, `EndSparing`, `EndRole`, `EndRecord` and `EndSubject` alone end the processes an owner holds\" as the one that signals before an end; and add it to the Enforcement bullet \"each end goes through `End`, `EndSparing`, `EndRole`, `EndRecord` or `EndSubject`\"."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says the stderr file holds only the current holder's output, but every spawned pusher of the target, lock losers and takeover pushers included, appends to it.
    fix: "In _lym/landing/summary.md, replace \"so the file holds only the current holder's output\" with \"so the file holds only what was written since the current holder took the lock, by it or by another pusher of the target\", and in the design-decisions bullet replace \"so each file holds only one holder's output\" the same way."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/proc/doc.go:30
    summary: The package doc's note on the signal senders names how SignalProcess and SignalGroup behave on Windows and that they return the raw syscall error, but not the new QuitProcess.
    fix: "In internal/proc/doc.go, extend the Windows sentence with \"and QuitProcess returns errors.ErrUnsupported\", and the next sentence to \"SignalProcess, SignalGroup and QuitProcess return the raw syscall error.\""
---

### [BLOCKING] A holder that exits on SIGQUIT leaves its group and descendants running

**Location:** internal/runproc/end.go#quitRecord

**Issue:** A Go pusher exits on SIGQUIT within `endGrace`, so `QuitRecord` returns it as ended.
The next `runproc` list prunes its record, since its pid is no longer present (`internal/runproc/record.go:236-240`).
`EndRecord(dir, HubOwner, pid, …)` then selects no record through `endsOnlyPID`, plans no unit and signals nothing.
The pusher was spawned with `Setsid` (`internal/proc/proc_linux.go:355-356`), so it leads its own group, and gitexec starts its git children without a parent-death signal.
Those children, such as a hung `git push` or ssh, which is the likeliest place the stall waits, are left running with no record that names them.
Before the diff, `EndRecord` sent SIGTERM and then SIGKILL to the leader's group.
The QuitRecord doc comment, `runproc/doc.go`, the new bullet in `PATTERN-child-processes.md` and the change description all claim `EndRecord` ends what is left, which is false on this path.
The integration test's holder has no children, so it cannot catch this.

### [MEDIUM] The stacks file is named on writes other than the holder's dump

**Location:** internal/runpusher/holder.go#keepStalledStderr

**Issue:** The file every spawned pusher of the target appends to is kept whenever its mtime is no older than a second before the quit.
A spawned takeover pusher's own Warn lines reach that file, since the logger's stderr sink is at Warn outside tests, so an older holder's file with no stacks reads as fresh once the takeover warns.
Once the holder exits, the lock is free while `quitRecord` polls and before the copy runs; a pusher that takes the lock in that window truncates the file, which also refreshes its mtime.
In both cases a file without the dump is logged as the stalled holder's stacks, the misleading outcome the summary says the mtime test prevents.

### [MEDIUM] The kept stacks file goes unnamed when this pusher does not take the lock

**Location:** internal/runpusher/holder.go#lockOrTakeOver

**Issue:** `stacks` reaches a log line only when `EndHolder` returns no error and the next `Lock` succeeds.
When `EndRecord` errs after the copy, or another pusher takes the freed lock first, the dump is kept in `.stalled.stderr` but no line names it, and the next takeover overwrites it.
The goal asks for the file to be named in the takeover's log line.

### [MEDIUM] QuitRecord's guards have no test

**Location:** internal/runproc/end_test.go#TestEnd

**Issue:** `QuitRecord` signals a registered process by pid; its caller-and-ancestor skip, its start-time match and its unlisted-pid return guard against signalling a process that is no stalled holder.
The diff adds no runproc test, and `TestEnd`'s scripted `world` has no quit seam, so a break of any guard passes every test.
The integration test reaches only the path where the holder is listed, live and exits within the grace.

### [LOW] A failed SIGQUIT send is swallowed

**Location:** internal/runproc/end.go#quitRecord

**Issue:** The error from `e.quitProcess(pid)` goes only to an Info line and is then overwritten by `await`'s.
On EPERM the function waits the full grace and returns nil, so `endHolder`'s warning that the stalled pusher was not sent SIGQUIT never fires.

### [LOW] The child-process rule's lists disagree on QuitRecord

**Location:** pattern/PATTERN-child-processes.md:45

**Issue:** The Rule line and its paragraph list `QuitRecord` among the ways processes are ended, while the bullet naming which functions alone end an owner's processes and the Enforcement bullet leave it out.
`runproc/doc.go` calls the same list the only ways processes are signalled, a different claim from the pattern's "ended".

### [LOW] The change description overstates what the stderr file holds

**Location:** _lym/landing/summary.md

**Issue:** The summary says the file holds only the current holder's output.
Every spawned pusher of the target appends to it, and the truncate at lock time clears only what came before; `runpusher/doc.go` and `lockAsHolder`'s doc state this correctly.

### [NIT] proc's package doc omits QuitProcess

**Location:** internal/proc/doc.go:30

**Issue:** The doc names each signal sender's Windows behaviour and raw-error contract, and the new `QuitProcess` is missing from both sentences.

## Rejected

- Scope lens finding 1 (LOW, scope, the stacks file unnamed on paths without the lock) is the same defect as the correctness lens's finding 3 and is kept once as F3 at MEDIUM.
- Affected-set lens F1 (MEDIUM, consistency, docs claim EndRecord ends what is left) describes the same defect as F1; its doc fixes are folded into F1's fix.
- Affected-set lens F3 (LOW, "signalled" against "ended") is folded into F6, which fixes both wordings in one place.
