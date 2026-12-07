---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmlisten/relay_test.go:43
    summary: The bump of farmwire.ProtocolVersion to 11 leaves three farmlisten tests pinning the literal protocol 10, and all three now fail.
    fix: "In package farmlisten's tests, which import farmwire, replace each hard-coded protocol 10 with the current version rendered from farmwire.ProtocolVersion (fmt.Sprint or strconv.Itoa): relay_test.go:43 \"this listener protocol 10\", state_test.go:36 \"... and this lym protocol 10\", and socket_test.go:95 \"protocol 10\" with its failure message on socket_test.go:96 (\"naming protocols 1 and 10\"). Then run `lym gate test ./internal/farmlisten` and confirm TestLeaseOfAFarmOfAnotherProtocolIsRefused, TestDownReason/AnotherProtocol and TestSocket/ALeaseOfAnotherProtocolIsRefused pass."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/runner_integration_linux_test.go#TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime
    summary: The test checks only the runner's opening and closing lines, so it still passes when the copy drops the report's text, which is the diagnostic the task exists to keep.
    fix: "In TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime, take the text between the opening line and the closing line from output (strings.Cut on each) and require it to be non-empty and to pass json.Valid, since the probe's report is far below the 256 KiB cut and so is copied whole. Unverified: that the test then fails once the copy of the content in crashReportText is broken; check it by removing the text.Write(content) call locally before restoring it."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runner.go#crashReportText
    summary: A FIFO the run's code leaves under a matching name makes os.Open block forever, so the runner writes no result and the caller waits out its whole allowance.
    fix: "In crashReportText, Lstat path before opening it; when the mode is not a regular file, write the opening line, a line saying the match is not a regular file and the closing line, and return without opening it. This also keeps a symlink from being followed."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runner.go#copyCrashReportsToOutput
    summary: Nothing bounds how many reports are copied and named; enough matches push the encoded RunResult past farmwire.MaxFrameBytes, and sendRunEnd then drops the whole result, exit 134 included.
    fix: "Add a named constant beside maxCrashReportBytes, such as maxCrashReports = 16, and have copyCrashReportsToOutput copy and name only the first maxCrashReports matches across all patterns; when more matched, write one output line naming how many were left out. Document the bound in the function's doc comment."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger door is called two-way, but the diff changes the farm wire message RunResult that another binary reads and bumps ProtocolVersion, so paired farms refuse leases until re-paired, and a revert needs a second re-pair."
    fix: "In the change description's ## Merge danger section, change the line to `**Door:** one-way`, leaving `**Blast radius:** farm` as it is."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runner.go#crashReportText
    summary: When os.Open fails, the copy gets its opening line and the error line but no closing line, against the doc comment's claim that every copy opens and closes with a line naming it.
    fix: "In crashReportText's os.Open error branch, write the \"farm runner: end of the crash report <name>\" line after the \"cannot be read\" line before returning, for example by routing that branch through the same closing Fprintf the other paths use."
---

### [BLOCKING] Three farmlisten tests pin protocol 10

**Location:** `internal/farmlisten/relay_test.go:43`, with `internal/farmlisten/state_test.go:36` and `internal/farmlisten/socket_test.go:95`

**Issue:** `internal/farmwire/messages.go` moves `ProtocolVersion` from 10 to 11, but three `farmlisten` tests hard-code `protocol 10` in the refusal text they expect.
`lym gate test ./internal/farmlisten` on this tree fails all three: `TestLeaseOfAFarmOfAnotherProtocolIsRefused`, `TestDownReason/AnotherProtocol` and `TestSocket/ALeaseOfAnotherProtocolIsRefused`, each now seeing `protocol 11`.
No file of `farmlisten` is in the diff, so the verify gate that ran on this tree did not reach them.
The earlier bump in `01a05af50` updated the same literals.

### [MEDIUM] The crash report integration test never checks the report's text

**Location:** `internal/farmserve/runner_integration_linux_test.go#TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime`

**Issue:** The test asserts the runner's opening and closing lines, which `crashReportText` writes whatever the file holds.
A copy that dropped the report's body would still pass, and that body, the crashed threads' stacks, is what the decision record's `No test seam` entry asks the farm to keep.
The change description also says the test pins that "the output and the result carry the report", which it does only for the marker lines.

### [LOW] A FIFO under a crash report name hangs the runner

**Location:** `internal/farmserve/runner.go#crashReportText`

**Issue:** The run's code owns the temp directory, so it can leave a FIFO named `dotnet-crash-1.crashreport.json`.
`os.Open` on it blocks with no writer, and the runner never writes its result.
The server ends the runner only when the caller gives up at its deadline (`internal/farmserve/runsession.go`, `endRunner`).
A symlink is no escape, since the runner shares the commands' namespaces, but a non-regular match is better skipped than opened.

### [LOW] An unbounded count of reports can drop the run's result

**Location:** `internal/farmserve/runner.go#copyCrashReportsToOutput`

**Issue:** Every match is copied, up to 256 KiB each, and named in `RunResult.CrashReports`.
`sendRunEnd` (`internal/farmserve/connection.go:490`) drops a result whose encoding passes `farmwire.MaxFrameBytes` (64 KiB, `internal/farmwire/conn.go:20`), so enough matches lose the exit code and every name.
A realistic crash leaves few reports, hence LOW.

### [LOW] The Merge danger door is called two-way for a wire format change

**Location:** `_lym/landing/summary.md`

**Issue:** The final-summary spec makes the door one-way for a format another binary reads.
`RunResult` is the message the farm binary sends and the gate reads, and the diff bumps `ProtocolVersion` for it.
A farm paired at 10 refuses leases until `lym gate farm pair` runs (`internal/farmlisten/relay.go:120-123`), and reverting the landing needs a second re-pair rather than undoing the effect.

### [NIT] An unreadable report's copy has no closing line

**Location:** `internal/farmserve/runner.go#crashReportText`

**Issue:** The `os.Open` error branch returns after the "cannot be read" line, while every other path ends with "end of the crash report", as the doc comment of `copyCrashReportsToOutput` promises.

## Rejected

- Scope lens note that the copy runs on any exit code, not only 134: a report exists only after a runtime crashed, so it adds nothing outside the `No test seam` entry.
- Handler check of a symlink under a matching name reading a file outside the run: the runner runs in the commands' own namespaces (`cmd/lymfarm/main.go`, `runAttempt`), so it reads nothing the run's code could not.
- Handler check of the copied report confusing the output counters: `goJSONCounter.handle` and `vstestCounter` pass non-event lines through, and `runnerCrash` reads the exit code and failures, which the copy does not change.
- Handler check of the local rerun losing the report: `retryTier` hands the first attempt to `recordFirst`, which writes its log, copy and caller's line included.
