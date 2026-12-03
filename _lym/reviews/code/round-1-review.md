---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:27
    summary: The change description claims no other internal/loomcli test decodes an envelope from a real lym subprocess's combined output, but smoke_prebootstrap_integration_test.go does so in two places.
    fix: "In `_lym/landing/summary.md`, replace the Design decisions bullet at line 27 with: \"Two subtests in `internal/loomcli/smoke_prebootstrap_integration_test.go` also decode a `lym` subprocess's combined output as one envelope: the `loom run` refusal and the `loom status`/`loom pause` refusals on a never-bootstrapped pair. Those refusals spawn no pane and log no warning, so this change leaves them as they are.\" No code change."
---

### [LOW] Change description's claim about other envelope decoders is false

**Location:** `_lym/landing/summary.md:27`

**Issue:** The summary says no other `internal/loomcli` test decodes an envelope from a real `lym` subprocess's combined output.
`internal/loomcli/smoke_prebootstrap_integration_test.go:44-56` runs `lym loom run` through `runLoomCLIWithEnvNoFatal`.
That helper returns combined output via `lymbin.RunWithEnv` (`smoke_helpers_test.go:61-63`).
The test then `json.Unmarshal`s the whole trimmed output.
`:132-144` does the same for `loom status` and `loom pause`.
Those paths are refusals on a never-bootstrapped pair and spawn no pane, so the code needs no change, but the claim as written is wrong.

## Holistic review

The fasit asks to find the timing the Tapestry subtest depends on and make it deterministic.
The archived failure in `_bolt/.lym/log-archive/seedchild-named-module-overrides/20261203T181328Z/verify/verify-6.log:42074` shows that `lym loom resume` exited 0 and printed its envelope on stdout.
A `level=WARN` line about a pane with no memory cap came before the envelope in the combined output, which broke the decode with `invalid character 'i' in literal true`.
Other archived runs show the second warning the summary names, `loom: could not restore the status pane on resume` (`internal/loomcli/resume.go:217`).
Decoding stdout alone removes that dependence.
The remaining waits are `waitForCurrentProducer` polls, bounded at 30s against a row that `startup_timeout_s: 600` keeps running.
The `goto` and `start` verbs check only the exit code, and a WARN line does not change it.
The archived `boot guard` and `zombie boot` warnings come from failures where `start` exited 1, which the summary attributes to reed, not to this test's timing.

`runInto` hands one `*bytes.Buffer` to both `Stdout` and `Stderr`, so `os/exec` shares one pipe and keeps the write order, as `CombinedOutput` did.
Group kill, the timeout error text, exit codes and start failures are unchanged.
The renamed environment test now asserts exact output that includes the stderr line, so it is tighter than at the base.
The `Root-Cause:` trailer names the defect the diff removes.
`two-way` / `tests` fits a change confined to test code and a testkit package.
The change follows PATTERN-test-only-code and PATTERN-test-isolation: the new runner lives in `internal/testkit/lymbin`, which is exempt for running the built `lym` under group kill.

## Rejected

- The split timeout path joins stdout and stderr with no separator in the error text (code-correctness noted this as cosmetic). It only affects how a diagnostic message reads, and the streams are still returned apart.
- No test of `RunWithEnvSplit`'s timeout on its own: it is one case on a timeout branch it shares with the combined path, which `TestRun_KillsTheGroupOnTimeout` covers. Per the rubric, that is no finding.
