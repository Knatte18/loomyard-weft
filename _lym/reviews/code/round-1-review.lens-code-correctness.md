```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff. I traced each function and branch the diff adds or changes with one concrete input.

**Functions and branches checked:**

- **`holdDiscussionWriteRunning`, writing layers:** two modules, `shuttle` and `shed`, each a per-worktree module rather than a hub-wide one (`configreg.go:175-176`). `configengine.LocalFile(anchor, m)` resolves to `&lt;anchor scratch&gt;/&lt;m&gt;.local.yaml`, so the worktree layer applies (`layers.go:141`). The `startup_timeout_s: 600` layer overrides the fixture's 2. `wait.go:730` takes the shorter of the startup window and the time to the run deadline, so the row stays in flight until the one-minute discussion deadline. That matches the comment. A failed `MkdirAll` or `WriteFile` fails the test. **Correct.**
- **`holdDiscussionWriteRunning`, empty or iteration-order case:** the two writes are independent, so map order does not matter. **Correct.**
- **`reseedAsTapestry`, seed present:** `os.Remove` succeeds, then `seedGoRun` writes the tapestry seed. With the seed absent, `os.Remove` errors and the test fails. **Correct.**
- **Moved helpers (`seedGoRun`, `plantStuckAtRecordSeed`, `readRunStatus`, `runLymVerb`):** the bodies are byte-identical apart from `jacquardVerbTimeout` becoming `lymVerbTimeout`, which is still 60s. A `ReadOrigin` failure, a missing status file and a process that cannot be run each fail the test. **Correct, behaviour unchanged.**
- **Tapestry case:**
  1. The goto leaves the run paused at Discussion-Write (`shedengine/goto.go:135`).
  2. On the resume, the state is paused, no run lock or driver lock is held and no live driver exists. The seed is go-driven, so it spawns a driver and exits 0 (`resume.go`, the `!driverLive` branch).
  3. The final `waitForCurrentProducer` needs the status running at Discussion-Write, and only the spawned driver writes that.

  The assertion follows from the resume. **Correct.**
- **ReseededJacquard case:**
  1. The goto leaves the run paused.
  2. `lym loom start` spawns the Go driver on the paused run (`start.go:154`, then the handshake).
  3. The in-loop wait sees the status running at Discussion-Write.
  4. The resume reads running with the run lock or driver lock held, takes the `succeed` "the run is already running" no-op and exits 0 (`resume.go`, the `StateRunning` branch).
  5. The final wait returns on its first poll, on status the start's driver wrote.

  **Not correct for the claim the test makes.** See F1.
- **Timeout and failure path of the waits:** each wait is bounded at 30s by `discussionRowPatience`. The discussion deadline is about 60s and the observed run took about 4s, so the row cannot leave running before the wait reads it. **Correct.**
- **Teardown:** `registerBootstrapTeardown` is registered before any verb runs. It kills the Go driver and the watchdog, runs reed Down to remove the tmux server, and waits for fixture processes. The 600s startup window lives inside the killed driver process. The halt that would follow the deadline never comes before the kill, and with the tackler and arbiter both set to 0 it would spawn no agent anyway. **Correct.**

**Findings:**

- **F1** — severity MEDIUM, class `design`
  - **Location:** `internal/loomcli/smoke_recordseedresume_test.go:252` and `:275-280`.
  - **Summary:** In ReseededJacquard the start's driver already has the run running at Discussion-Write before `lym loom resume` runs. The resume takes the "already running" no-op, so the post-resume `waitForCurrentProducer` passes on status written before the resume. The case passes unchanged with the resume deleted or turned into any exit-0 no-op. Its share of the test's name and doc ("After the resume each run shows Discussion-Write running", "ResumeRunsDiscussion") is never checked: nothing reads the resume envelope's `message`, and no state change is caused by the resume.
  - **Evidence:**
    - `resume.go`: `if status.State == shedengine.StateRunning { if driverLive || runLockHeld || driverLockHeld { succeed(... "the run is already running") ...` returns before any spawn.
    - `smoke_recordseedresume_test.go:272-273`: the in-loop wait already sees running at Discussion-Write after `start`.
    - `_lym/landing/summary.md` concedes: "The re-seeded case's resume then finds a running run and is a no-op success."
  - **Fix direction:** assert the resume envelope's message or state in both rows: "a Go driver was spawned" for Tapestry and "the run is already running" for ReseededJacquard. Alternatively, rename or re-document the second row so it claims only that the resume succeeds over a run the start put to work.

Tool calls:
1. grep of `configengine` and `configreg` for `HubWide`: my context lacked whether the worktree-local layer applies to `shuttle` and `shed`.
2. grep of `configreg.go` for the `shuttle` and `shed` module rows: same reason, to confirm neither module is hub-wide.
