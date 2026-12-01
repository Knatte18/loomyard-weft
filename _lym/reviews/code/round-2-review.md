---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "internal/farmlisten/state.go is unchanged in the range; the len(s.Farms) == 0 branch of State.DownReason still reads \"no farm is connected; way forward: it connects once the farm machine's shortcut starts its server\"."
  - id: F2
    status: resolved
    answer: "TestStartProbes row ANamespaceStepThatFailsRefuses passes a missing -test-read-only path; both --probe and serve exit 4 naming the namespace cause (tier1 run, passed)."
  - id: F3
    status: open
    answer: The exit 5 path of lymfarm --probe still has no test and no seam; SelfCheck takes only a context and both ends use the package's fixed token.
  - id: F4
    status: resolved
    answer: probeClosedPort now returns the mirrored-networking way forward only when errors.As finds a net.Error whose Timeout() is true; any other dial error gets its own loopback line.
  - id: F5
    status: resolved
    answer: TestStartProbes row AClosedPortThatAcceptsRefuses points -test-closed-port at a listener of the test and wants "was accepted" (tier1 run, passed).
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/farmlisten/state.go#DownReason
    summary: "The goal's last D9 point, `lym gate status` showing a down farm's reason, is still not built: a farm refused by a start probe never connects, so status shows the existing no-farm reason, whose way forward (start the shortcut) is wrong for a server that started and refused."
    fix: "In internal/farmlisten/state.go, State.DownReason, change the string returned in the `len(s.Farms) == 0` case so its way forward also covers a farm whose server refused to start. For example: \"no farm is connected; way forward: it connects once the farm machine's shortcut starts its server; when the farm's window names a failed start probe, fix the cause it names, and `lymfarm --probe` on the farm lists every cause\". Keep the opening \"no farm is connected; way forward: it connects once the farm machine's shortcut\" unchanged: internal/farmlisten/state_test.go row NoFarm asserts that prefix, internal/gatecli/farmrun_integration_linux_test.go:579 asserts the prefix \"no farm is connected\", and internal/gatecli/farm_test.go:79 and internal/gatecli/farmroute_integration_linux_test.go:100 assert substrings of it. Unverified: whether any other test compares the whole string; only a grep for \"no farm is connected\" was run. The probe code stays in place. Carrying the probe cause itself to the caller needs a protocol change and is not part of this fix."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: design
    location: cmd/lymfarm/main.go#probeCommand
    summary: "The binary-failure exit code 5 of `lymfarm --probe`, which the entry exports to the start script and the self-update, still has no test: farmserve.SelfCheck takes only a context and both ends hold the same fixed token, so no input of a test can make it fail."
    fix: "Give the self-check a test-only way to fail, then test exit 5. (1) In internal/farmserve/probe.go, change SelfCheck to take the caller end's token as a parameter, `SelfCheck(ctx context.Context, callerToken []byte) error`, and pass it to the caller end's farmwire.Handshake in place of selfCheckToken; export the fixed token as `SelfCheckToken` so cmd/lymfarm passes it in production. A different token makes farmwire.Handshake's hmac.Equal proof check fail (internal/farmwire/conn.go, Handshake). (2) In cmd/lymfarm/main.go, give probeCommand its own test-only boolean flag, for example `-test-self-check-mismatch`, parsed beside the flags serveOptions reads, which hands SelfCheck a token of the same length with a differing byte. (3) Add a row or a test in internal/farmserve/probe_integration_linux_test.go that runs `lymfarm --probe -test-root <dir>` with ProbeFlags and that flag, and asserts exit 5 and the line \"the farm server binary failed its handshake self-check\". If the parent rules a seam out, the alternative is a `No test seam` record entry for the exit 5 path, which the fixer cannot write. Unverified that the new test fails once the exit 5 path is broken, since no such test exists yet to break."
---

### [MEDIUM] `lym gate status` still shows no reason for a farm refused by a start probe

**Location:** internal/farmlisten/state.go#DownReason
**Issue:** The amended entry's D9 asks that `lym gate status` show a down farm's reason. A server that fails a start probe exits before it dials, so the listener holds no farm and `DownReason` returns the no-farm line, whose way forward tells the operator to start the shortcut. That is the step that has just failed. The parent ruled this in scope; the range leaves the file untouched.

### [MEDIUM] `lymfarm --probe` exit 5 is untested and unreachable from a test

**Location:** cmd/lymfarm/main.go#probeCommand
**Issue:** The entry exports two failure exit codes of `--probe` to later tasks. Exit 4 is driven by every refusing row of `TestStartProbes`. Exit 5 is not driven, and cannot be: `farmserve.SelfCheck(ctx)` runs both handshake ends over one package-level token in memory, with no input a test controls. The parent ruled this in scope; the range adds no seam and no test.

## Focus answers

- `TestStartProbes` against `probeNamespaces`: the function has one refusal return, reached for both a start failure and a wait failure. Row `ANamespaceStepThatFailsRefuses` reaches it through a wait failure, since the runner fails to bind the missing `-test-read-only` path onto itself. Both `--probe` and `serve` exit 4 naming the cause. Verdict: covered.
- `TestStartProbes` against `probeClosedPort`: the accepted return is reached by `AClosedPortThatAcceptsRefuses` and the timed-out return by `AClosedPortConnectThatHangsRefuses`. The refused path returns nil and is reached by `SeptimsSetupPasses`, which probes a port the probe binds and closes itself. No row reaches the return for a dial error that is neither refused nor timed out, which the F4 fix added. An address with no port, such as `-test-closed-port 127.0.0.1`, would reach it deterministically. The bind-failure return of `closedLoopbackAddress` is not reachable from a test without a seam. This round is incremental, so the gap is noted here and not raised: a new finding must be BLOCKING, and an untested message branch is not.
- `probeClosedPort` error classification: correct. ECONNREFUSED returns nil. A `net.Error` whose `Timeout()` is true, which `net.DialTimeout` returns once its bound passes, gets the mirrored-networking way forward. Every other error, such as EADDRNOTAVAIL, ENETUNREACH or a malformed address, gets its own line wrapping the cause, with the loopback way forward. An accepted connect is closed and reported separately.

Evidence: `lym gate test ./internal/farmserve --tier 0 --tier 1 -- -run 'TestStartProbes|TestProbeReaders' -count=1` passed. All six `TestStartProbes` rows, `TestProbeReaders` and `TestProbeReadersMatchThisHostsTables` passed.
