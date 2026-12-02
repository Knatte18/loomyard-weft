```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and checked each goal point for a change that builds it.

**Decisions.** The record's `## Decisions` is empty and it has no `Added after Discussion` entries, so the goal points come from the board entry under `## Goal`:
- **G1:** Land marks the landing target push-now before its deploy, and waits up to a bound for origin's branch to hold the landed tip.
- **G2:** A deploy refused only because the tip is not yet on origin runs again after the push, instead of halting.
- **G3:** The halt takes its log path from the verify result just judged, not from the landing failure record on disk.
- **G4:** When `recordFailure` cannot write a record, it removes the earlier one, so a stale record is never read as the current failure.
- **G5:** When the gate call failed before running any test, the halt says so and gives a way forward that fits.

**Per change:**
- **C1** (`internal/battenshed/land.go`): the new `LandedOnOrigin` and `PushLanded` seams, `pullAndDeploy` split into `pull` and `deploy`, and `waitLandedOnOrigin` with its bound constants, Stuck reasons and pause handling. Traces to G1.
- **C2** (`internal/battenshed/land.go`): after a failed deploy, it reads origin again; when origin lacks the tip, it waits and deploys once more. Traces to G2. It retries on any failed exit while origin lacks the tip rather than matching the refusal text. That is a narrower test of "refused only because the tip is not on origin", not new scope; `_lym/landing/summary.md` "Design decisions" gives the reason.
- **C3** (`internal/battencli/land.go`): wires `LandedOnOrigin`, reading held when git or pushes are off, and `PushLanded`, which sets the push-now mark on the landing ledger entry and restarts the pusher. Forced by C1, since its seams need production wiring. The header comment rewrite is forced too.
- **C4** (`internal/fabricengine/warpforward.go`): the new `Fabric.HeadOnOrigin`. Forced by C3: only fabricengine runs git, so the read has to live there.
- **C5** (`internal/battenshed/doc.go`, `land_test.go`): doc and tests for C1 and C2. Forced.
- **C6** (`internal/landingshed`): `spentGateOf`, `spentGate.log`, and the `endSpent`/`haltSpent`/`judge`/`failAsCulprit` call sites now take the judged `verifytree.Result`. Removes `failedGateLog` and the `ReadLandingFailure` reads on halt paths. Traces to G3.
- **C7** (`internal/landingshed/verifygate.go`): `recordFailure` is split into `recordFailure` and `writeFailure`, and the earlier record is cleared whenever none is written. Traces to G4. Clearing on every no-write result (timeout, unjudged, budget-only) is wider than the entry's "cannot write". It still serves the entry's stated purpose, "a stale record is never read as the current failure", so it is not unrequested scope.
- **C8** (`internal/landingshed/fixerrun.go`): `spentGate.ranNoTest` and `causeAndWayForward`. Traces to G5.
- **C9:** `verifyGate.check` is removed and its callers move to `checkResult`. Forced by C6: once every production caller takes `checkResult`, `check` would be called only by tests, which `PATTERN-test-only-code` forbids.
- **C10** (`internal/landingshed/finalize_gate_test.go`): the fixture writes a failed tier summary line instead of `FAIL`. Forced by C8, since a bare `FAIL` log would now read as a call that ran no test.
- **C11** (`fixerrun_test.go`, `verifygate_test.go`): new rows. Forced, as tests of C6, C7 and C8.
- **C12** (`internal/landingshed/doc.go`, `internal/verifytree/doc.go`): docs that C6, C7 and C8 made stale. Forced.
- **C13** (commit 05af63073): re-breaks comment lines across the files the first two commits touched. Forced by the comment lint on lines those commits wrote; it changes no behavior.

**Per decision:**
- G1 is built by C1, C3, C4 and C5.
- G2 is built by C2 and C5.
- G3 is built by C6, C9 and C11.
- G4 is built by C7, C11 and C12.
- G5 is built by C8, C10 and C11.

**Findings:** none. Every change traces to a goal point or is forced by a change that does, and every goal point has a change that builds it.

Tool calls:
1. `git show --stat` of commits 05af63073, eb94d1947 and c2bad15eb, to group hunks by commit. My context held the combined diff pieces, not which commit each hunk came from, and in particular not what the comment-fix commit touched.

No throwaway repositories were created.
