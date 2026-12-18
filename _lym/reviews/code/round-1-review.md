---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: docs/research/reed/typing-lag/typinglag_linux_test.go:621
    summary: The finalize marker puts a package that takes about 100 s into finalize's tier 2, past PATTERN-test-speed's 60 s default package budget, and the package has no exempt entry, so this change's own finalize fails on a quiet host.
    fix: "The run's parent chooses one of three, since the budget keys are guard keys a run may not write. (a) The hub orch or the operator, from the prime worktree, adds a `gate.package_budget_exempt` entry `{package: github.com/Knatte18/loomyard/docs/research/reed/typing-lag, budget_sec: 180}`, and the code stays as it is. (b) The fixer cuts the test's run below 60 s in docs/research/reed/typing-lag/typinglag_linux_test.go. The run on this tree took 97.3 to 100.2 s for about 12 cases of 200 keys, about 7.5 s a case, so lowering `keysPerCase` from 200 to 80 is the candidate; it makes new runs no longer comparable with the report's 200-key figures. That it lands under 60 s is unverified until a tier 2 run of the package measures it. (c) Drop `finalize` from the marker and accept that the test does not guard at landing, against the Goal's last step."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: docs/research/reed/typing-lag/typinglag_linux_test.go:479
    summary: At finalize the test now fails when more than a tenth of its keys miss a 2 s echo, a real-time bound that PATTERN-test-speed forbids when a loaded machine can reach it, and finalize runs it beside other packages under load.
    fix: "The run's parent chooses one of two. (a) Accept the bound as it stands. The study recorded p99 echo times of 90 to 900 ms with busy windows at load 11 to 56 (report.md, Verdict), so the bound sits well above what load added there. (b) The fixer changes the fail condition at line 479 to `len(r.latencies) == 0` alone and leaves the timeouts to the logged line. That widens an existing limit, so the commit needs a `Loosened-Check:` trailer, and no measurement on the branch names a cause for it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/reed/typing-lag/typinglag_linux_test.go:128
    summary: "The `childStarts` field comment gives the server's status jobs as an example of the processes it starts, and reed's bar runs no such job any more."
    fix: "In docs/research/reed/typing-lag/typinglag_linux_test.go:128, change the comment to `// childStarts counts the processes the server started during the case, as sampling saw them.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:35
    summary: "The change description's blast radius `tests` names less than the diff can break: a failure of the test now in the finalize gate stops a landing."
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** landing`."
---

### [BLOCKING] Finalize now runs a package past its time budget

**Location:** `docs/research/reed/typing-lag/typinglag_linux_test.go:621`

**Issue:** The `finalize` key lists tier 2 with scope `all`, and `PartitionOnlyTests` marks the test for that key, so every landing now runs `TestTypingLag`.
I ran it through the gate on this tree: `--- PASS: TestTypingLag (100.21s)`, re-run `97.33s`.
The gate printed "took 100.3s on neve, over its budget of 60s, the default, and 97.5s on neve in its re-run".
It passed only because the host was busy around the re-run.
`pattern/PATTERN-test-speed.md:321-323` says that a package the change touches and that is still over budget fails the call.
The hub's `package_budget_exempt` lists no entry for this package, and only the operator or the hub orch may add one.
The way out is a trade-off between a config write, the study's comparability and the Goal's guard, so the parent decides.

### [MEDIUM] The 2 s echo bound now gates landings

**Location:** `docs/research/reed/typing-lag/typinglag_linux_test.go:479`

**Issue:** `measureTyping` fails the test when more than `keysPerCase/10` keys miss `keyTimeout` (2 s).
Before this change the test ran only by hand.
At finalize it runs beside other packages at `-p=4`, and its busy cases add four busy windows on top of that load.
`pattern/PATTERN-test-speed.md:260` forbids a real-time bound that a loaded machine can reach.
The study's figures sit an order of magnitude under the bound, so the risk is low, and relaxing the bound needs a loosened-check cause that no measurement gives.

### [LOW] childStarts comment still names status jobs

**Location:** `docs/research/reed/typing-lag/typinglag_linux_test.go:128`

**Issue:** The comment gives "its status jobs" as an example of the processes the server starts.
Since `59ce71b62` a redraw starts no process, and the diff removed the test's last reference to jobs everywhere but here.

### [LOW] Blast radius understates what the diff can break

**Location:** `_lym/landing/summary.md:35`

**Issue:** The diff turns a test that ran by hand into part of the finalize gate.
If the change is wrong, a landing's finalize call fails, through the package budget (F1) or a flaky run (F2).
That is broader than `tests`.

## Rejected

- report.md's "The measurement" section still says the test runs only by hand and has the `reed_no_jobs` variant (affected-set finding 4). Rejected: the report is a dated measurement record, and `PATTERN-research-preamble` has a change that does not act on a study leave the report as it was. The change description states this choice.

## Notes on the focus entries

- Leftovers: the `@lym_*_command` log filter matches the binding and click command options in `internal/reedengine/bindings.go`, which the run logged, so it is not stale. The `childStarts` comment is stale (F3).
- The bar's content: `reed attach` spawns the watchdog from the built `lym` binary, where `testing.Testing()` is false, and the run logged `status-format[0..3]` drawing `@lym_*` options with no `#()` job. The new comment claims only that each case draws the bar as reed pins it, which holds.
- The marker: `onlyTestsInFile` reads the keys `[darn-write finalize]`, `PartitionOnlyTests` marks the test for `--gate finalize`, and no other skip list names it. Tier 2 is `farm: true`, so a peer may run it. A host without tmux skips with a named prerequisite. The budget and the bound are covered under F1 and F2.
- The documents: the bench doc and report read as dated records (see Rejected).
- Commit c3b255c67: its claims and its `Root-Cause:` line hold against the diff, `59ce71b62` and `TestStatusFormats_RunNoJob`.
- The test passes on this tree: one tier 2 gate run of the package, `passed 1 failed 0`, every case echoing 200 of 200 keys. The change description's "has not been run" was true of the writer.
