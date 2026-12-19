```yaml
lens: fix-way-forward
outcome: reported
```

I checked every way forward the fix added (fix-way-forward lens) and found one that cannot be carried out.

**Ways forward the fix introduced:**
- **Notes for the plan writer:** the run files a board note in the `test-cut` project for `internal/driftcli`. This can be done: project `test-cut` (P4) exists on the board.
- **D7:** a `tier: 1` row's `latest.measured` falls after the measuring call's start. This can be checked after the run's first `tier1` call. `internal/orchengine` and `lymnet/farmserve` are named as having no such row.
- **D3:** a new rig support file with no build constraint, plus a `_linux` support file. Both can be made. The bound on a rig file's build constraint can be checked.
- **D4:** cited farmserve tests keep one case per cited clause through the real mode. These are the tests as they stand today, so it can be done.
- **D5 Kept:** checks the background credits to the package's tests without a test name keep "a test or row through the real mode". See the finding below.
- **D6:** one `//testtiming:keep` line on the folded table, `TestCLITree_EveryCommand` staying serial, and the two-way `//lym:` marker rule. All can be done.
- **D8:** the widened rename rule and the rewrite of a background clause that moves into a D2 row. Both can be done.

**Finding:**

[MEDIUM] D5 Kept, new bullet: "keeps a test or row through the real mode: in `lymnet/farmserve`, the start probe's refusal of a server run as root".
- **Summary:** the step cannot be done for the root refusal. No real-mode test of it exists, and a gate run cannot start the server as root.
- **Evidence:**
  - The refusal is held today by a `tier0` table row: `lymnet/farmserve/probe_test.go:38` in `TestProbeMachine`, which wants `"runs as root"`, and `:40`, its `wantAbsent` row.
  - Neither `probe_integration_linux_test.go` nor any other farmserve test runs the server as root.
  - So "through the real mode" names a test the cut cannot build. The bullet should require that `TestProbeMachine`'s root row is kept.
  - The other half of the bullet is fine: the namespace mask and no-capability start are already real-mode assertions in `TestRunnerNamespacesAndMounts` (`namespace_integration_linux_test.go:79-83`).

I created no throwaway repositories.

Further tool calls:
1. `lym board --help` and `lym board list`: to check that a `test-cut` project exists for the note. My context did not hold the board.
2. A grep of farmserve's `probe_test.go`, `probe_integration_linux_test.go` and `namespace_integration_linux_test.go`: to find which tests hold the root refusal and the namespace mask. My context had only the test function names.
