---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: No runtime.GOOS-conditional skip is left in either package; OS-bound subtests are no longer generated, which PATTERN-test-speed admits for subtests and table rows.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
---

No new finding.
All four round 1 findings are resolved.

## Focus questions

1. **GOOS skips:** none left.
   The remaining `.Skip` calls in the two packages name a missing prerequisite.
   The remaining `runtime.GOOS` uses select an expected value, a launch line or a subtest to generate.
2. **OS-bound subtests:** each new platform filter (`boundTo`, `runBound`, `runOnPOSIX`) matches the condition of the skip it replaces.
   `CheckTmuxFloorNoProbeOnWindows` is generated on Windows only.
   `TestServerSerial_RealTmux`, all of whose subtests are POSIX-bound, moved to a `!windows` file.
   The pty stubs for non-Linux builds now fail, and every subtest I traced to them is generated on Linux only.
   The prerequisite skips (tmux, shell, symlink, uid 0, memory-capping systemd manager) remain.
3. **Folded tier0 tests:** the assertions of the folded tests survive in the diff of the fix commits.
   `TestWaitParentExit` still asserts no poll for a zero pid and a return after the third poll.
   I broke no code myself, since this round writes only the review file.
   The round 1 fixer report records a red run for each folded assertion.

## Checks run

- `lym gate test --upto 2 ./internal/reedengine ./internal/reedcli` exited 0: 1681 discovered, 1680 passed, 0 failed.
  The one test skipped on the farm host, `PaneMemoryScope`, was rerun on this machine by the gate.
- `go vet` of both packages passes for Linux and with `GOOS=windows`.
- `GOOS=darwin go vet` fails inside `internal/proc`, which the fix commits do not touch.
