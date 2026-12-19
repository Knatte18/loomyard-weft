---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: decision
    location: cmd/testtiming/redundancy.go#runRedundancyCapped
    summary: Goal item 2 asks that the cap hold on any machine, a farm host included; on a Linux host whose user manager cannot cap a scope the cap is an 8 GiB RLIMIT_DATA on each process, which bounds neither the measurement's tree nor its swap use and kills nothing
    fix: "Held by the run's parent; no listed added entry settles it, so it is carried. The arbiter's ruling arbiter-r1-602679 chose option (a) and its premise holds in the code: internal/proc/memorycap_linux.go#runMemoryCapped calls runDataLimited when the probe finds no scope, and runDataLimited sets RLIMIT_DATA on the started process alone. The two choices stay: (a) accept the per-process data-segment limit as Goal item 2's cap on a scopeless Linux host, as the ruling does, with the code and the wording in cmd/testtiming/main.go and redundancyRunMemory's comment left as they are; or (b) build a tree-wide cap for a scopeless host in internal/proc, which has none today. No change to the target is needed under (a)."
prior:
  - id: F1
    status: resolved
    answer: runPackageTimings now returns an error for a go test ended by a signal (ExitCode -1), RunMemoryCappedVia returns treeKilled, runRedundancyCapped logs it and returns a cap-kill error ahead of the exit-status branch, and the change description states each case.
  - id: F2
    status: open
    answer: Held by the parent, and no listed added entry settles it; the arbiter's ruling settles it in substance, so it is carried at LOW for the parent to close.
  - id: F3
    status: resolved
    answer: The package doc, redundancyRunMemory's comment and the change description now state the scope case, the per-process data-segment case on a scopeless Linux host and the job object on Windows.
  - id: F4
    status: resolved
    answer: SIGINT, SIGTERM and SIGHUP are forwarded through startForwarding, an ignored one left ignored, and tie_linux.go sets Pdeathsig SIGKILL with the starting goroutine locked to its thread through the wait, so the capped process, which holds the flock and the gate slot lease, ends with the outer one.
  - id: F5
    status: resolved
    answer: The Check by hand step now says the figure is the largest single process's peak, before and after alike.
  - id: F6
    status: resolved
    answer: "Re-run in this review with lym gate test --tier 0 ./cmd/lym -- -run '^(TestSpawnObservability_ProductionSpawnsAreLogged)$': PASS, so the change description's account of it as run and passed holds."
  - id: F7
    status: resolved
    answer: The exit-status branch renders exitErr.ProcessState, which reads exit status N or signal name.
---

### [LOW] Scopeless Linux host caps each process alone (carried F2)

**Location:** `cmd/testtiming/redundancy.go#runRedundancyCapped`
**Issue:** Held by the parent and carried, since no listed added entry settles it.
The arbiter's ruling arbiter-r1-602679 accepted option (a), and the code matches that ruling's premise: `runMemoryCapped` in `internal/proc/memorycap_linux.go` falls to `runDataLimited` when the probe finds no scope, and that limits the data segment of each process.
The wording in `cmd/testtiming/main.go` and in `redundancyRunMemory`'s comment states this weaker bound.

## Rejected

These were judged and not raised.
In an incremental round a new finding must be BLOCKING, and none of these is.

- Focus 1, kill reporting.
  With a scope: when the capped process is killed, `killed` makes the outer process return an error, and nothing is written.
  When the timing `go test` itself is killed, ExitCode is -1, `runPackageTimings` fails and no report is written.
  When a coverage `go build` is killed, that package's report gets an `Error:` section and the run fails its `failed` count; `treeKilled` also fails the outer process.
  When a test binary of the timing run is killed, `go test` exits 1 as for an ordinary failing test.
  That package's timings are then partial, and the report is written and spliced into the tracked file.
  The outer process exits 1 with "do not trust a report it wrote".
  The change description states this case ("whether a report was written is decided by the capped run's own error").
  The F1 fix of round 1 prescribed this behaviour, and the file is tracked, so git restores it.
  On a scopeless Linux host nothing is killed: an allocation past the limit fails, and the Go runtime's out-of-memory exit is reported with its exit status.
- Focus 2, the callers and the doc of `RunMemoryCappedVia`.
  `runRedundancyCapped` handles `killed`, `treeKilled` and `err`.
  `internal/testcover/runner.go#runTestBinary` keeps calling `RunMemoryCapped`, which drops `treeKilled`, as it did before this change; that file is unchanged.
  The doc comment of `RunMemoryCappedVia` defines `killed` and `treeKilled`, but not what `err` holds (the wait's or start's error, or one wrapping `ErrMemoryCap`).
  It also leans on `RunMemoryCapped` for the means of capping and for the empty `cmd.ExtraFiles` rule.
  That breaks scribe's self-contained rule.
  Its `killed` sentence also says "the kernel ended cmd itself with SIGKILL", but the code reports any SIGKILL of cmd that `cmd.Cancel` did not send, an outside `kill -9` included.
  These comment defects are LOW, below this round's bar.
- Focus 3, the outer process signalled alone.
  SIGINT, SIGTERM and SIGHUP are forwarded to the capped process.
  On a scope host that process is the testtiming process itself, since systemd-run and the scope shell exec into it.
  A SIGKILL of the outer process reaches it through Pdeathsig.
  The machine-wide lock is an `oslock` file lock and the gate slot a lease, and both are freed when the capped process ends.
  A signal other than SIGKILL leaves `killed` and `treeKilled` false, so `killScope` does not run and the capped process's own children are not killed at once.
  Those children are the timing `go test` and a `go build`.
  They write to pipes the dead process read, so they die on their next write.
  Before this change, the one process ended the same way.
- Focus 4, the claims.
  The package doc, `redundancyRunMemory`'s comment and the change description each state the scope case, the scopeless Linux case and Windows, and they match the code.
  `GOOS=windows go vet ./cmd/testtiming ./internal/proc` passes.
  The Check by hand step names its command and the meaning of the figure.
  The account of `TestSpawnObservability_ProductionSpawnsAreLogged` as run and passed was confirmed by running it.
