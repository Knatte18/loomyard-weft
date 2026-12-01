---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/farmlisten/state.go#DownReason
    summary: "The goal's last D9 point, `lym gate status` showing a down farm's reason, is not built: a farm refused by a start probe never connects, so status shows the existing \"no farm is connected\" reason, whose way forward (start the shortcut) is wrong for a server that started and refused."
    fix: "The parent picks one. (a) Accept that the cause stays in the farm's own window, and change the way forward in the `len(s.Farms) == 0` branch of `State.DownReason` in internal/farmlisten/state.go so it also covers a farm that refused to start. For example, append that when the farm window names a failed start probe, the fix is the cause it names, and that `lymfarm --probe` on the farm lists every cause. Then update every test that asserts that reason's text; which tests do so was not read, so this is unverified. (b) Build the carriage of the probe cause to the caller, which the change description judges to need a protocol change, as a board note for a new task. The fixer leaves the probe code in place either way."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/probe_integration_linux_test.go#TestStartProbes
    summary: No test drives a failing namespace probe (probeNamespaces' error path), the one D9 start probe whose refusal no row reaches.
    fix: "Add a row to the table in `TestStartProbes`, for example `ANamespaceStepThatFailsRefuses`. Its flags are `append(farmkit.ProbeFlags(t), \"-test-read-only\", filepath.Join(t.TempDir(), \"missing\"))`, and its wantCause is `a runner's namespaces, mount steps or seccomp filter failed`. Under `-test-root` the runner binds each `-test-read-only` path onto itself (`RunInit`, internal/farmserve/namespace_linux.go), and a missing path fails that bind, so both `--probe` and `serve` should exit 4 naming the cause. The existing loop asserts both."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-tests
    location: cmd/lymfarm/main.go#probeCommand
    summary: "The binary-failure exit code 5 of `lymfarm --probe`, which the entry exports to the start script and the self-update, has no test: SelfCheck runs over a fixed token in process, so no test can make it fail without a seam."
    fix: "The parent picks one. (a) Record a `No test seam` entry for the exit 5 path of `lymfarm --probe`, since `farmserve.SelfCheck` has no input a test can break. (b) Add a test-only flag to `serveOptions` in cmd/lymfarm/main.go that makes the probe mode's self-check fail, such as a token of the wrong length handed to one end. Then add a `TestStartProbes` row asserting exit 5 and the `the farm server binary failed its handshake self-check` line."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/probe.go#probeClosedPort
    summary: "Every dial error other than ECONNREFUSED is reported as \"was not refused within\" with the mirrored-networking way forward, including EADDRNOTAVAIL, ENETUNREACH and a malformed address, which are not hangs."
    fix: "In `probeClosedPort`, after the ECONNREFUSED check, return the mirrored-networking message only when the error is a timeout: `var netErr net.Error; errors.As(err, &netErr) && netErr.Timeout()`. Any other error returns its own line, such as `a connect to the closed loopback port %s failed: %w; way forward: check that the loopback interface is up`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/probe_integration_linux_test.go#TestStartProbes
    summary: "The closed-port probe's accepted branch (the dial succeeds) has no test row."
    fix: "Add a row to `TestStartProbes`. It opens a `net.Listen(\"tcp\", \"127.0.0.1:0\")` listener in the test, closed via `t.Cleanup`, passes its address as `-test-closed-port`, and wants the cause `was accepted`. `lymbin.StartFarm` makes no network namespace, so the farm reaches the test's loopback listener."
---

### [MEDIUM] `lym gate status` does not show a down farm's probe reason

**Location:** `internal/farmlisten/state.go#DownReason`

**Issue:** The board entry's Takes lists "the down reason in lym gate status", and D9 says "`lym gate status` shows a down farm's reason".
The diff touches neither `internal/farmlisten/state.go` nor `internal/gatecli/status.go`.
A server refused by a start probe never dials the listener, so `DownReason` falls to the branch that reads "no farm is connected; way forward: it connects once the farm machine's shortcut starts its server" (`internal/farmlisten/state.go:79-80`).
That way forward is wrong for a server the shortcut did start.
The change description says the cause stays in the farm's own window, because carrying it to the caller would need a protocol change.
That is the writer's own call; neither the entry nor an Added entry records it.
The parent has to choose between the narrow wording fix and a new task.

### [MEDIUM] No test drives a failing namespace probe

**Location:** `internal/farmserve/probe_integration_linux_test.go#TestStartProbes`

**Issue:** `TestStartProbes` has refusal rows for a listed swap, a missing `wsl.conf` and a hanging closed port.
No row reaches `probeNamespaces`' error return, so a namespace probe whose error is dropped, or one that never fails, passes every test.
A mount step that fails can be provoked under the test mode through `-test-read-only` on a missing path.

### [MEDIUM] Exit 5 of `lymfarm --probe` has no test and no seam

**Location:** `cmd/lymfarm/main.go#probeCommand`

**Issue:** The entry exports two failure exit codes of `--probe` for later tasks to read, and only exit 0 and exit 4 are asserted (`probe_integration_linux_test.go:776-786`).
Swapping the two codes on the self-check path, or a `SelfCheck` that never fails, passes every test.
`SelfCheck` takes no input a test can break, so covering it needs a seam or a parent's `No test seam` record.

### [LOW] Non-timeout dial errors are reported as a mirrored-networking hang

**Location:** `internal/farmserve/probe.go#probeClosedPort`

**Issue:** Any error other than ECONNREFUSED is reported as "was not refused within" with the `networkingMode=nat` way forward.
An unreachable network, an address not available or a malformed `-test-closed-port` gets a wrong cause and a wrong way forward.

### [LOW] The closed-port probe's accepted branch has no row

**Location:** `internal/farmserve/probe_integration_linux_test.go#TestStartProbes`

**Issue:** The `err == nil` branch of `probeClosedPort`, which refuses when something listens on the probed port, is never run by a test.

## Rejected

- code-tests, ParseRunnerArgs' refusal of a directory count that does not fit `-probe`: the server is the arguments' only writer, an internal caller the code trusts, so a misuse test is not owed.
- code-tests, ReadWSLConf's comment and quote stripping untested: no recording holds a comment or quoted value, and the stand-in rule bars a hand-written one; the acceptance criterion's cases are all covered.
- code-tests, the `wsl --update` way forward untested: no kernel a gate runs on refuses the filter, and the record accepts the Windows side as untested.
- code-correctness, a fault in the binary's runner mode during the namespace probe exits 4, not 5: the entry defines the binary's own failure as the handshake self-check, and D9 makes the namespace probe a machine probe.
- code-affected-set, NIT on inline `.wslconfig`, `[wsl2]` and `wsl --shutdown` literals: they are Windows and WSL names, not names lym owns that can go stale, so `PATTERN-code-conventions` does not reach them.
