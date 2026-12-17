---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/sandboxhub/runner.go#Run
    summary: A sandbox child ended by the daemon's stop answers context canceled with the way forward re-run, or status -1, and never names the stop or the row's read to check first
    fix: "In sandboxhub.Run, right after child.Run() returns, check ctx.Err() first, before the exit-error branch. When it is non-nil, return an error that names the stop, such as fmt.Errorf(\"sandbox: the row %s on %s was asked to end because its context ended (%w); its write may have landed; way forward: check with the row's read, such as board get or tender status, before a retry\", admission.Row.ID, admission.Target, ctx.Err()). Return it whether Wait gave context.Canceled after a clean exit or an ExitError from SIGTERM. The existing branches stay as they are for a context that has not ended. os/exec's Wait returns ctx.Err() for a clean exit once Cancel succeeded (exec.go:805-809 and 940-944), so today a landed write reads as a failed start that says re-run."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:441
    summary: The overview's creelengine module line and its creel paragraph at line 1264 still list five broker verbs and leave out broker-sandbox
    fix: "In docs/overview.md, line 441 (the internal/creelengine row) reads `broker-start`, `broker-list`, `broker-end`, `broker-relaunch` and `broker-git`. Change it to `broker-start`, `broker-list`, `broker-end`, `broker-relaunch`, `broker-git` and `broker-sandbox`. Make the same change to the list at line 1264 (\"The daemon's socket also carries the broker verbs ...\"), and check that the sentence after that list still reads right for the sandbox verb."
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/creelcli/smoke_broker_sandbox_test.go#checkSandboxIsDrivenThroughTheBroker
    summary: The drift defer subtest asserts only that two refusal strings are absent, so a call that never reached the child, such as an unreachable broker or a JSON error envelope from sandboxcli, passes the test named PassesItsCallerCheck
    fix: "In the subtest ADriftDeferOfASandboxRunPassesItsCallerCheck, add a positive assertion that out holds text only the drift defer child prints. Also assert that out does not open with the JSON error envelope sandboxcli's output.Err prints. Unverified: which text drift defer prints on the seeded darn run with no drift state. Run the subtest once and pin a word-for-word fragment of that output. Unverified: that the subtest still fails once callerBy refuses a sandbox caller."
---

### [MEDIUM] A child ended by the daemon's stop is reported as a failed start that says re-run

**Location:** `internal/sandboxhub/runner.go#Run`

**Issue:** The runner sets `Cancel` to send SIGTERM and `WaitDelay` to `childStopGrace`.
When the daemon's context ends and the child finishes its write and exits 0 inside the grace period, `exec.Cmd.Wait` returns `context.Canceled`.
That error is not an `*exec.ExitError`, so `Run` answers "sandbox: run the row …: context canceled; way forward: re-run".
The caller is told to re-run a write that has already landed, which goes against D7's rule to check with the row's read before a retry.
When SIGTERM kills the child, the answer carries status -1, which the CLI shows as 255, and nothing says the daemon stopped.
Verified against Go's `os/exec/exec.go`: line 805 calls `Cancel`, and lines 940-944 prefer the watcher's `ctx.Err()` over a clean exit.

### [MEDIUM] The overview's broker verb lists miss broker-sandbox

**Location:** `docs/overview.md:441`

**Issue:** The diff adds `broker-sandbox` in `creelengine/protocol.go`, `IsBrokerVerb` and `creelengine/doc.go`, and it edits other lines of `docs/overview.md`.
Two lists of the daemon's broker verbs in that file still name only five: the `internal/creelengine` module row at line 441 and the creel paragraph at line 1264.

### [LOW] The drift defer smoke step passes without reaching drift defer

**Location:** `internal/creelcli/smoke_broker_sandbox_test.go#checkSandboxIsDrivenThroughTheBroker`

**Issue:** The step checks only that `out` contains neither "drift defer refused: the caller" nor "strand broker refused".
It checks no exit code and no text the child writes.
A failure before the child runs would pass, such as `creel: …` from an unreachable broker or a `ResolveWorktree` error in `runThroughBroker`.
The acceptance criterion asks that the deferral not be refused by drift defer's caller check, so the step must show that the check ran.

## Rejected

- The focus's first entry, whether D3's drift defer permit and D7's detached-driver environment rule landed: both are already at the merge base. `checkParentCaller` and `callerBy` with `sandboxhub.RunMayWrite` are in `internal/driftcli/amend.go:110-165`, and the Amend and defer section is at `internal/driftcli/doc.go:51`, both last changed by `f42e5fb54`. `driveEnviron` is in `internal/loomcli/drivewiring.go:537-551`. The change description's claim holds, so no scope gap.
- The race on `srv.ctx`: it is set before `go srv.accept`, and every connection handler is in the daemon's wait group, so no handler reads it unset and `Run` waits for every live sandbox call.
- TestDecide lacks its own sandbox rows for a peer in no pane and a non-orch strand of the prime: placement runs before every verb and is held by `PlaceOfAProcessInNoPaneRefused`, and the prime orch row covers a caller in the prime. A duplicate sandbox row would be redundant under the rubric's test economy.
- Merge danger `two-way` / `creel`: the diff adds a socket verb that an older daemon refuses as unknown, so the client retries it. It changes no record, board or config format, so the call holds.
- An import cycle or a CLI import in strandbroker: `go list -deps` of `internal/strandbroker` shows no `*cli` package.
