```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the reviewer's proposals that the fixer fixed as proposed (F1–F10, F12–F16) and found nothing to report.

No findings.

What I checked:
- **F1 (send by name):** a hub or tier variable that equals the session's still goes. The last entry of each name wins, so the session X=a, hub X=b, tier X=a case sends X=a.
  - The sent `LYM_GATE_TEST_PID` is overridden by the runner's own marker.
  - A sent prebuilt-binary variable would be overridden by the farm's prebuild, and `gateEnv` strips it before the call anyway.
- **F3/F8 probe:** asking for a lowering to `{0,0}` makes `prlimit64-with-old` fail without the filter, since it then returns "allowed". The skip and read rows fit the filter's null-new and null-old branches.
- **F7 (`runFilterSupported`):** the constant-false guard compiles. The parent cross-compiled for 386, arm and arm64, and built for windows.
- **F13 background file:** every clause maps to a test or to review alone. `TestRunnerNamespacesAndMounts` does check "loopback alone, up" (`namespace_integration_linux_test.go:69`).
- **F16:** keeping the runner's removal and documenting why is the review's own either/or branch, and `TestRunnerMode` still checks it.

One thing I noticed that is not a defect: F2's skip means the "reads 1 after `ulimit -c 0`" criterion runs only on a host whose hard core limit is at least 1. Under the gate's hard limit of 0 it skips, which is inherent to the proposal and tied to the deferred F11.

No further tool calls were made; my context already held every changed file.
