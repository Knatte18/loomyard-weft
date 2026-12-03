---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/smoke_helpers_test.go:250
    summary: lymVerbTimeout's doc comment names runLymVerb as the runner it bounds, but the new runVerb closure in smoke_recordseedresume_test.go uses it too
    fix: "In internal/loomcli/smoke_helpers_test.go, replace the comment line above `const lymVerbTimeout` with `// lymVerbTimeout bounds each lym verb a smoke test runs as a subprocess.` so it names no consumer."
---

### [NIT] lymVerbTimeout's doc comment lists one consumer

**Location:** `internal/loomcli/smoke_helpers_test.go:250`

**Issue:** The comment reads "lymVerbTimeout bounds each lym verb runLymVerb runs as a subprocess."
The diff adds a second consumer, the `runVerb` closure at `internal/loomcli/smoke_recordseedresume_test.go:102`.
The sentence is now an incomplete consumer list, the kind of perishable specific the comment rules forbid.

## Holistic review

The range is one commit, 44764df0a, which changes only `internal/loomcli/smoke_recordseedresume_test.go`.
The decision record's added entry asks for exactly this: a test-only fix in which the test's lym verbs run with `loggedInAccountEnv`, as `smoke_driverstrand_test.go:203` does.
The diff builds it and nothing else.

I ran `lym gate test --tier 2 ./internal/loomcli -- -run TestRecordSeedStuck_ResumeRunsDiscussion` on this host (Neve).
Both subtests passed, Tapestry in 6.97s and ReseededJacquard in 7.63s.
The farm figure in the change description (3 of 3 failing before, 3 of 3 passing after) could not be re-run from here.

Verdicts on the focus entries:

- **`runVerb` against `runLymVerb`.**
  The closure passes the same `skipWalkPush` entries, the same `lymVerbTimeout` and the same `t.Fatalf` on a process error.
  It also appends the two `loggedInAccountEnv` entries.
  `verbEnv` copies `skipWalkPush` into a fresh slice, so the package variable is never written through.
  `runLymVerb` cannot take extra environment, and `runLoomCLIWithEnvNoFatal` is the helper the closure wraps.
  A local closure for three call sites is no defect.
- **Consistent home and state directory.**
  `lymbin.RunWithEnv` appends the extra entries after `os.Environ()`, so the subprocess sees the temp `HOME` and `XDG_STATE_HOME`.
  The detached driver from `start` or `resume` inherits that environment, since `drivewiring.go` never sets its `Env`.
  The goto, start and resume verbs, and the driver, share one temp home and state directory.
  The test process reads only the worktree's status file and locks, and the tmux socket directory comes from the inherited `TMUX_TMPDIR`, so neither depends on the home.
  `t.TempDir` registers its single removal at the subtest's first call, which comes before `registerBootstrapTeardown`'s kills.
  So the temp home is removed after the driver is killed.
- **What holds Discussion-Write running.**
  With account 1 logged in, the account pick passes and the launch reaches the providerless binary.
  The pane then waits out shuttle's 600-second startup window (`holdDiscussionWriteRunning`), bounded by motif's one-minute discussion deadline.
  This does not depend on a claude binary, on network or on real auth: the login is a credentials file and the binary is the nonexistent providerless path.
  Timing is the same as on the merge base for a host with an account.
- **The test comment, the Root-Cause trailer and the summary's cause.**
  The quoted error, "no account the hub's letters map to holds a login on this machine", appears at `internal/shuttleengine/claudeengine/accountverbs.go:119` and `accountrow.go:262`.
  `internal/loomcli/resume.go:125-167` bears out the path from a failed run to a spawned driver.
  With the state not running and neither lock held, resume spawns a Go driver for a go-driven seed.
  So none of the three reads is wrong for a run that had already stopped.
  The trailer names the test's dependence on the host's account registry, which is the defect the diff removes.
- **The rest of the summary.**
  The Verification section gives before and after figures.
  The comparison to the driver-strand smoke test holds.
  `two-way` with blast radius `loomcli` fits a test-only change that touches no record format, config meaning or outward push.
  The summary names `lym` verbs, which are the repository's own subject, and names no board, record or gate tooling.

The diff adds no assertion, removes none and loosens no check.
The directive declares no PATTERN changes.
