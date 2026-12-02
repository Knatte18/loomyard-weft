```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I ran each changed branch on a concrete input. I found no BLOCKING or MEDIUM defect and two LOW items.

**Traces that held**
- **`sendVerified` / `gateHoldRefusal`:** `Run.Send` with a live-pid hold file in `runDir` passes the idle wait, then returns `*SessionBusyError`, and no `SendText` call is made. A recordless send has `runDir == ""`, so the guard returns nil. A dead or unparsable pid, or no file, also returns nil. The gate closures I read never send to their own writer, so no hold of their own refuses them. The other `sendVerified` callers (the pending prompt delivery, the sequence send, the conditioned send) run outside an entry, so the hold is gone by then.
- **`Runner.Send`:** the early check now calls `gateHoldRefusal` and keeps its error type and message, so `TestGate_HoldsWriterInputWhileEntryRuns` is unaffected.
- **`settlerRefusal`:**

  | Marker | Clock | Caller | Result |
  |---|---|---|---|
  | none | n/a | not the arbiter | `held` is false, so it is admitted. `now` is never called because `&&` short-circuits. |
  | found | before the deadline | not the arbiter | refused as held |
  | found | past the deadline | not the arbiter | admitted |
  | found | past the deadline | the arbiter | refused with "no arbiter attempt holds the stop" |

  The old `Before(marker.Deadline)` semantics are unchanged. `preRun` is the only place that builds `circlingDeps`, and it sets `now`.
- **Tests fail with the defect in place:** the fixer showed this by running the tests with each guard removed. With `held := found`, the Records "past its deadline" row and the Refusals "arbiter past deadline" row failed. With the `sendVerified` check removed, `TestGate_HoldRefusesSendPastTheIdleWait` failed, because a real send went out. The geometry-error row fails if the `arbiterCallerErr` check is removed, since the fake's marker read would otherwise be consulted and the verb would pass.
- **`TestGateHolds_ReadsOnlyALiveHolder`:** the live-pid row depends on `isAlive` being unswapped. The two tests that swap it, `TestReadAgentWaits` and `TestReadAgentActivity`, are not parallel, so their swap is restored by `t.Cleanup` before parallel tests resume. `math.MaxInt32` exceeds the Linux `pid_max`, so no process holds it.

**Findings**
- **LOW, `internal/loomcli/circling.go`, `preRun`'s `arbiterCallerErr` block:** an unreadable geometry now refuses every strand caller, not only a would-be arbiter. `ReedGeometry` fails only when the worktree's `.git` entry can't be read or statted. Before the change, a non-arbiter caller with no marker was admitted in that case. This follows the review's proposal. It adds a refusal whose way forward is "re-run the verb".
- **LOW, same block:** `ReedGeometry` runs in `preRun`, and `runArbiterStrand` reads it again inside. If the second read fails, the caller reads as not the arbiter, which is the original F5 misreport. The window is the gap between two `.git` entry reads, which is too narrow to act on.

**Tool calls**
1. One Bash call read `agentwait_test.go:30-48` and `activity_test.go:82-98`, to see whether the tests that swap `isAlive` run in parallel with the new test. My context lacked those files.
2. The same call grepped `circlingDeps{` outside `circling.go` and `circling_test.go`, to find other builders that could leave `now` nil. There are none.
3. The same call read `hubgeom.ReedGeometry` (`hubgeom.go:55`), to see how it fails. My context lacked it.

I created no throwaway repositories.
