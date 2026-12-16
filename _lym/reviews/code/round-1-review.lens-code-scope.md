```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the amendment diff (`afd9d64`) to a goal point of the decision record.

**Decisions** (goal points under `## Goal`; the record has no `Added after Discussion` entries):
- G1: run the tented smoke flows as one broad flow over one hub, one tenter approval and one daemon.
- G2: fold the other test files' narrow tests into a few broad tests per family.
- G3: cut fixed waits, such as keep-warm cap waits, to test seams.
- G4: drop logged measurements that assert nothing.
- A: the package runs within 60 s in tier2 with no `package_budget_exempt` entry, and keeps coverage of the three tented paths.

**Changes and what they trace to:**
- C1, `smoke_broker_hostruns_test.go`: drops the tented merge and reset corners and their helpers (`diverge`, `requireRefusedReset`, `recordPath`/`records`). The corners are the fast-forward, an abort to another start, a continue after a reset, a merge or reset with HEAD on another branch, and a reset over an origin branch with commits of its own.
  - Traces to A's budget, under the Change section's opening line ("fewer, larger and broader tests under PATTERN-test-speed's test economy").
  - A's coverage clause still holds: each of the three tented paths keeps one tented call per step (clean merge, conflict staged and continued, abort, Master's reset, wrong-role refusals).
  - The dropped corners are held by `TestHostMerge_StepsActOnTheOwnBranchOnly` (`broadhostmerge_linux_test.go:147,306,338,358`) and `TestResetForTent_MovesOnlyTheOwnBranch` (`hostreset_test.go:264,272`).
- C2, `smoke_broker_test.go:723` (old lines): drops the tented `shuttle join &lt;id&gt;` of a live run that waited out the keep-warm cap.
  - Traces to G3 and A.
  - The join-by-id path is still reached by the dead-run join (`smoke_broker_test.go:742`). The cap exit that names the run is still reached by the second start (`smoke_broker_test.go:726`).
- C3, the `brokerKeepWarmCap` comment rewording at `smoke_broker_test.go:56`: traces to G3 through the open carry-over `short-keepwarm-cap-unmeasured-margin`.
- C4, the doc comments of `checkGatedKindsRunOnTheHost` and `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`, and the step-3 comment: forced by C1 and C2.
- Parent changes brought by merge `6cdb0f456` (beamcli, dobbyengine, battencli, `cmd/lym/filelength_test.go`) are not this task's work and are excluded from the amendment.

**Decisions and the changes that build them (amendment only):**
- G1: none new; the settled side already built it, and C1 keeps it.
- G2: none new; the settled side built it.
- G3: C2, C3.
- G4: none new; the settled side built it.
- A: C1, C2. Whether the package now meets 60 s is a measurement for the handler, not a trace gap.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and no goal point is left without a change that builds it.

**Tool calls:** none made. No throwaway repositories created.
