```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Per change**

1. **`StartOnAddressFrom` added to the test kit.** `internal/testkit/farmkit/farmkit.go:204-226` is new. It picks the address through a caller-supplied `draw` function and draws again when the bind finds the address in use.
   - Traces to: Goal, first `Seen` (the `TestUpdate/ACallerOfAnotherBuild…` race), and the `Added after Discussion` entry ("farmkit.StartOnAddressFrom now draws a new address on EADDRINUSE").
2. **`StartOnFreePort` now calls `StartOnAddressFrom` with `FreeAddress`.** `farmkit.go:197-202`.
   - Forced by change 1: it keeps a single retry loop instead of two.
3. **`addressBelowEphemeralPorts` takes `testing.TB`.** `update_integration_linux_test.go:105`.
   - Forced by change 1: the function must match the `draw func(testing.TB) string` type.
4. **Both `TestUpdate` subtests start their first listener through `StartOnAddressFrom`.** `update_integration_linux_test.go:278-280` and `:400-402`.
   - Traces to: the first `Seen` and the added entry.
   - The board names only the first subtest. The second one, `AnUpdatedServerWhoseStartProbesFail…`, has the same probe-then-bind race in the same test function, so it counts as the same defect under "make it hold". No finding.
5. **New `testdata/busyspin` spinner.** `internal/farmserve/testdata/busyspin/main.go:1-18`.
   - Traces to: Goal, second `Seen` (`ACPUWatchdogQuit`), and the added entry ("a testdata Go spinner now keeps every GOMAXPROCS thread busy").
6. **The `ACPUWatchdogQuit` row runs the spinner.** It adds a `program` field, builds the spinner before the run, and now runs `./busyspin.test` and checks for `busyspin.test`. `runner_integration_linux_test.go:420-421`, `:444-455` and `:493-495`.
   - Traces to: the second `Seen` and the added entry.
7. **`buildTestdataCommand` helper extracted, and the seccomp probe's inline build replaced by a call to it.** `runner_integration_linux_test.go:166-174` and `:301`.
   - Forced by change 6: the row now builds a testdata command the same way the seccomp probe did. With two call sites the helper meets the extract-at-two-call-sites rule instead of copying the build. No finding.

**Per decision**

- **Goal, first `Seen` (TestUpdate):** built by changes 1, 2, 3 and 4.
- **Goal, second `Seen` (ACPUWatchdogQuit):** built by changes 5, 6 and 7.
- **Goal, `Idea` ("find what each case races with and make it hold, or say why it cannot"):** built by changes 1–7 together. The commit messages and their `Root-Cause:` trailers name each race.
- **Added after Discussion, "No test seam":** the diff adds no red-first test, which matches the entry. Its two claims are built by change 1 (commit `caa0e882a`) and changes 5–6 (commit `559ba6702`).

**Findings**

None. Every change traces to a decision or is forced by one that does, and every decision has a change that builds it. No `Pattern-Departure:` trailer appears in the range, and none is needed.

**Tool calls**

None. My context already held the diff, the decision record, the commit messages and the call sites.

**Throwaway repositories**

None created.
