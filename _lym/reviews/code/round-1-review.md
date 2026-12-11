---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmattempt.go:546
    summary: When the dependency deadline passes during the extra-language loop, the attempt logs a misleading warning, skips every later group and sends the run to the farm without those dependencies instead of falling back, contrary to the new runFarmAttempt doc and farmdoc.go; no test reaches this path
    fix: "In runFarmAttempt's extraGroups loop (internal/gatecli/farmattempt.go:546-552), before the logger.Warn/continue, add the same check the run's own language gets at farmattempt.go:537-539: `if ctx.Err() == nil && errors.Is(dependencyCtx.Err(), context.DeadlineExceeded) { return tierResult{fallback: fmt.Sprintf(\"gathering the dependencies the farm lacks took longer than %s: %v\", dependencyBound, err)} }`. Add a row to TestRunFarmAttemptJudgesOnTheCallersSide (internal/gatecli/farmattempt_test.go) whose lease answer names a missing dependency of another language and whose tree stalls only for that language (a stalledTree variant that returns an empty archive for language \"\" and blocks on ctx for any other), with farmDependencies of 1ms, checking checkFallback with the same text. Unverified: that endedLease's answer can carry a MissingDependencies entry whose language splitMissingDependencies sorts into extraGroups; read splitMissingDependencies and endedLease before writing the row."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/dependencies.go:483
    summary: DependencySource.run sets no WaitDelay, so at the deadline only the toolchain program is killed and a child that inherited its stdout or stderr pipe keeps cmd.Output blocked, leaving the gate call and the lease hung
    fix: "In DependencySource.run (internal/farmlisten/dependencies.go:478-494), set `cmd.WaitDelay` after exec.CommandContext to a short bound, such as a named constant of a few seconds, so Wait closes the pipes and returns once the context's kill has happened even if a grandchild still holds them. Unverified: which children `go mod download` or `dotnet nuget locals` start on this machine; the fix holds whatever they are."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmattempt.go:187
    summary: The decision record's fix for the stalled fetch asks for a deadline and a fetch client with a timeout; the diff adds only the deadline and leaves DependencySource.Client nil, so fetchFile still uses http.DefaultClient
    fix: "Where runFarmAttempt's tree builds its farmlisten.DependencySource (internal/gatecli/farmattempt.go:187-189), set Client to an *http.Client whose Transport is a clone of http.DefaultTransport with ResponseHeaderTimeout set from a named constant, and no Client.Timeout, so a server that stalls before answering is cut off without cutting short a large download that is still arriving. The context deadline keeps bounding a stall mid-body. If the writer's reading in the change description stands instead, leave the code and defer the gap to the run's parent for a ruling."
---

### [MEDIUM] Extra-language dependency gathering past its deadline does not fall back

**Location:** `internal/gatecli/farmattempt.go:546`

**Issue:** The new doc comment on `runFarmAttempt` (`farmattempt.go:492-493`) says an attempt that passes the dependency bound falls back.
`farmdoc.go:200-201` says the same, ending "an attempt that passes it runs the tier here".
The extra-language loop gathers under the same `dependencyCtx`, but on any error it logs "this machine cannot send them" and continues (`farmattempt.go:547-551`).
When the deadline passes there, that group and every later one fail at once, and the run goes to the farm without them.
The new test row reaches only the run's own language.
Both the correctness and affected-set lenses raised this; the two reports are merged here.

### [MEDIUM] The dependency deadline does not end a toolchain program whose child holds its pipes

**Location:** `internal/farmlisten/dependencies.go:483`

**Issue:** `run` uses `exec.CommandContext` and `cmd.Output()` with a buffer for stderr, and sets no `WaitDelay`.
When the context ends, the program is killed, but `Wait` still waits for the pipe-copying goroutines.
They end only when every holder of the pipes has exited.
A `git` that `go mod download` starts for a direct fetch inherits those pipes, so a stall there survives the deadline.
The gate call and its farm lease then hang, which is the fault the fourth goal section asks to remove.

### [MEDIUM] The fetch client with a timeout that the record asks for is not built

**Location:** `internal/gatecli/farmattempt.go:187`

**Issue:** The fix text of the record's fourth section reads "bound the dependency step with a deadline of its own, and give the fetch a client with a timeout".
The diff builds only the deadline.
The change description's design decisions explain why it leaves `DependencySource.Client` alone: a whole-request `Client.Timeout` would cut short a large download.
That is the writer's own call; the record holds no ruling or added entry that accepts it.
A transport-level header timeout meets the request without that drawback.

## Rejected

- A broken tree store that new leases keep joining is never removed (focus 1): every failing checkout empties the list, a sibling that checks a tree out whole may list it again, and the store goes once the lease count reaches zero, which matches the doc comments on `broken`, `discardBroken` and `leaveLease`. Under steady overlap a corrupt store costs one run per failure, which the old `active` count also allowed.
- `fsx.AtomicWriteBytes`'s `MkdirAll` could bring back a removed store holding only a stale list: the store is removed only when no other lease is counted, or by a trim that runs once no run holds slots; `endLease` leaves the store before `sched.release`, so no `markHeld` overlaps a removal.
- Join and leave pairing (focus 2): every grant path that calls `joinLease` ends through `endLease` exactly once (cancelled answer, `endRun`, `cancelRun`, connection teardown), and a zero `dir` skips both the join and the leave.
- Lstat-then-OpenInRoot race (focus 6): the runner is its PID namespace's init and has ended, so nothing of the run changes the path; an intermediate `tmp` link resolves to the same file for both calls or is refused by `os.Root`. `keepBuild` renames the build directory and reads nothing from it.
- Results buffer sizing (focus 5): a worst-case 32 MiB file framed as base64 JSON chunks is about 43 MiB, under `ResultsBufferBytes` of 64 MiB; the per-run bound is now 8 MiB of output plus 64 MiB of results, and no other doc describes a single buffer.
