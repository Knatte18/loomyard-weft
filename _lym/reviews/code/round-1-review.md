---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/resume.go:336
    summary: "A namespace lookup that failed reads the same as a process that is gone, so a live confined session holds nothing and no caller learns of the doubt."
    fix: "In internal/proc/proc_linux.go make `PIDInNamespace` return `(int, bool, error)`. Return an error when `os.ReadDir(\"/proc\")` fails, and when the status of a process whose namespace link already matched cannot be read for a reason other than the process being gone (`os.ErrNotExist` or `syscall.ESRCH`); let `innermostPID` return its read error for that. Keep skipping a process whose namespace link cannot be read, since other users' processes always refuse it, and state that limit in the doc comment. Give the stub in internal/proc/proc_windows.go the same signature with a nil error. In internal/shuttleengine/claudeengine/resume.go make `liveHolder` return that error as a fourth result. `checkResumable` then sets `warning` in the form of its unreadable-entry warning (a live holder of the session could not be ruled out) and continues. `sessionHolder` sets `unreadable` and continues. `registryHoldsLiveEntry` treats it as no holder, as its comment says of an unreadable entry. Update the doc comments of `PIDInNamespace`, `liveHolder` and `sessionHolder` to match. `liveHolder` is the only caller of `PIDInNamespace`, and those three functions are the only callers of `liveHolder`. No new test is needed."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/proc/proc_linux.go:70
    summary: "Two untouched comments still say a pid of another namespace means nothing to the reader, which the new translation contradicts."
    fix: "In internal/proc/proc_linux.go:70 replace \"A pid recorded under another name identifies no process to the caller.\" with \"A pid recorded under another name cannot be looked up as it stands.\" In internal/shuttleengine/claudeengine/doc.go:509 replace \"since its pid means nothing to the reader\" with \"since the prober does not look for its process in that namespace\"."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shuttleengine/claudeengine/doc.go:500
    summary: "The doc says a leftover entry of an ended confined session matches no process, but the kernel reuses namespace inodes, so it can match an unrelated one that only the start time rules out."
    fix: "In internal/shuttleengine/claudeengine/doc.go:500 replace the sentence with two: \"A leftover entry of a confined session that ended blocks no resume.\" and \"It matches no process, or one in a later namespace of the same number, whose start time differs from `procStart`.\""
---

# Code review, round 1

The diff makes the change the Goal asks for.
From the host, `SessionHolder` and `CheckResume` now find a live session registered in another PID namespace, and a leftover entry blocks no resume.
No listed PATTERN entry is violated, and the `Root-Cause:` trailer names the defect the diff removes.

I ran `TestClaude_HolderInAnotherPIDNamespace` through the tier1 gate: all four cases passed and none was skipped.

### [LOW] A failed namespace lookup reads as no holder

**Location:** `internal/shuttleengine/claudeengine/resume.go:336`, from `internal/proc/proc_linux.go:81`
**Issue:** `PIDInNamespace` answers `0, false` both when the process is gone and when `/proc` or a matched process's status cannot be read.
`liveHolder` turns both into "holds nothing".
`SessionHolder` then returns no error and `CheckResume` no warning, so `relaunchForReprompt`, which refuses on either, goes ahead.
The same function treats an unreadable start time as held, "so two processes never drive one session".
The severity is LOW because no ordinary case triggers it: it takes resource exhaustion or a security module that denies the read.

### [NIT] Two comments still call such a pid meaningless

**Location:** `internal/proc/proc_linux.go:70` and `internal/shuttleengine/claudeengine/doc.go:509`
**Issue:** `PIDNamespace`'s comment says a pid recorded under another name "identifies no process to the caller", and the next function finds that process.
The prober paragraph gives "its pid means nothing to the reader" as its reason, a few lines below the text saying the holder lookup resolves it.

### [NIT] A leftover entry can match a process

**Location:** `internal/shuttleengine/claudeengine/doc.go:500`
**Issue:** Namespace inode numbers are reused.
This host's session registries hold two entries, with different pids and start times, that both name `pid:[4026532970]`.
A leftover entry can therefore match an unrelated process, and the start-time comparison is what keeps it from blocking a resume.
The behaviour is right and the stated reason is incomplete.

## Focus answers

- **Lookup that fails for another reason:** F1.
  For a reader on the host, a same-user process in a nested user and PID namespace had a readable link and `NSpid` line when I tried it.
  A reader inside a confinement cannot see sessions outside it; it found no holder before the diff either, and the package doc states that Bound.
- **Namespace matching:** no defect beyond F3's wording.
  Inode reuse is caught by the start time, and an entry with no `procStart` then holds unproven, the safe answer.
  An entry with no `:pid:[` part, an unreadable own namespace and Windows all keep the old lookup.
  Ignoring the machine id changes nothing from before.
  The start time counts ticks since boot, so it is comparable for a translated pid as long as both sides share a time namespace.
- **Docs and comments:** the Bound is correct; F2 and F3 are the stale or incomplete text.
- **Consumers of the pid:** each is correct with a translated pid.
  The orch's start registers it and later compares it with `SessionHeldError.PID`, and both now name the host process.
  The step stop uses only whether a holder exists, and the relaunch prints the pid.
  The prober still reads such an entry as unproven, which the Goal does not ask to change.
- **The test:** tier1 is right, since it starts a process.
  Dropping the namespace or the pid comparison fails a row, and so does dropping the start-time check or reading every such entry as held.
  I reasoned these through and did not run them as mutations.
  The skip on a refused user namespace leaves the fix unexercised on such a host, but it names a missing prerequisite, as the repository's rules allow and `peer_netns_linux_test.go` does.

## Rejected

- The blast radius `claudeengine` names too little: the lookup lives in that module, and its consumers only act on the answer it gives.
- The gone-namespace row repeats the row for a pid the namespace lacks: one varies the namespace and the other the pid, and the first is the leftover case the Goal names.
- `liveHolder` takes `alive` and `startTime` as parameters but calls `proc` directly for the namespace: `processLiveness` already does the same, and the new test drives the real lookup.
