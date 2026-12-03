```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record, which has no `Added after Discussion` entries.

**Decisions (goal points of the board entry under `## Goal`)**
- **G1:** the catch-up skips a run whose code worktree is detached, as it would a run with nothing to push. Built by C1 and C2.
- **G2:** the run is reported once. Built by C3.
- **G3:** the dobby keeps scheduling the rest of the hub. Built by C2: the catch-up succeeds, so `catchUpSucceeded` clears `catchUpOwed`.
- **G4:** the run's push waits until its branch is checked out again. Built by C2, which leaves the run unpushed, and by C1, whose `Detached` read drops once the branch is back. A later catch-up then reads the run as an ordinary `Ahead` run and pushes it. That includes the pass-scoped catch-up each `lym batten run` makes (`internal/battencli/wire.go:951`).
- **G5:** the instructions for planning and granting a before measurement forbid detaching HEAD in the task worktree. The entry offered this or a supported way to measure; this change takes the instructions. Built by C6.

**Changes**
- **C1** `internal/battencli/catchup.go` `readRunForCatchUp`, plus the `HubCatchUp` doc line: reads `Detached` through `fabricengine.ReadDetachState` as detached with no marker. Traces to G1 and G4.
- **C2** `internal/dobbyengine/catchup.go`: the `CatchUpRun.Detached` and `CatchUpReport.Detached` fields, the `run.Ahead && run.Detached` case and the `CatchUp` doc. Traces to G1, G3 and G4.
- **C3** `internal/dobbyengine/catchupwait.go` `reportDetached` and `internal/dobbyengine/loop.go` field `catchUpDetached`: one log line and one notice per run while catch-ups keep listing it. Traces to G2.
- **C4** `internal/dobbyengine/doc.go`: describes the new behaviour. Forced by C2 and C3.
- **C5** tests: the `TestCatchUp` row, the `TestRun_CatchUp` case and the `TestHubCatchUp` case. Forced by C1, C2 and C3.
- **C6** `contracts/orchrole/orch-role.md` (granting) and `contracts/stencils/darn/darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md` (planning). Each adds one line that forbids the detach and names a separate checkout. Traces to G5.
- **C7** commit `fcb0a8ef5`: only re-breaks the diff's own comment lines at sentence boundaries. Forced by C1–C4.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Throwaway repositories created: none.
