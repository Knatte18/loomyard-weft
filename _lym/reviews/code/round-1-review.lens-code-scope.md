```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the record's `## Change`. The lens found no findings, and I made no tool calls.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries.
- **D1:** once tenter tags a release holding 9dd6a60, require it in `go.mod`.
- **D2:** bring the agent policy's parity with tenter's `cli/testdata/lym-agent/grants.yaml` at that version.
- **D3:** confirm points 1 and 3 through the parity and escape tests, not by reading.
- **D4:** the release notes name point 2: every tented machine moves to the new tenter build at once.

**Changes and what each traces to.**
- **C1, `go.mod`:** the require line moves from tenter v0.6.0 to v0.7.0 (diff 001-root.diff lines 9–10). It traces to D1.
  - Tag v0.7.0 resolves to feab708.
  - 9dd6a60, 41db1b0 and d168f1d are all ancestors of feab708 (checked with `git merge-base --is-ancestor` in /home/knatte/Code/tenter-LYMHUB/tenter).
- **C2, `go.sum`:** the two v0.6.0 lines are swapped for the two v0.7.0 lines (diff lines 22–25). C1 forces this change.
  - The h1 sum and the go.mod sum match `go mod download -json` output: Sum `kTupER7…`, GoModSum `0umSKyZ…`.
  - No other module line changes.

**Decisions and the changes that build each.**
- **D1:** built by C1, with C2 forced by it.
- **D2:** no change is needed, so its absence is no gap.
  - `diff -r` of `cli/testdata/lym-agent` between the v0.6.0 and v0.7.0 module trees printed SAME_TESTDATA.
  - `internal/tenting/agentpolicy_test.go:29` reads that file from the required module version, so C1 moves the parity target with it.
- **D3:** no code change is needed.
  - The parity test (`agentpolicy_test.go:37`) and the hub-shaped tented starts (`agentpolicy_hub_linux_test.go:29,63`) already exist and run against the required version.
  - Whether they passed is for the mechanical gate to report (rubric, Do not flag).
- **D4:** carried by the change description, not by the diff.
  - `_lym/landing/summary.md`, the bullet on the lock moving from `approved/.lock` to `approved.lock`, says every tented machine should move to the new lym build together.
  - The commit message's second bullet in b4f23e0 also names the lock move.

**Findings:** none.
- Every change traces to a decision or is forced by one.
- No decision lacks the change it needs.

**Tool calls:** none. Everything this lens needed was already in my context.

**Throwaway repositories:** none created.
