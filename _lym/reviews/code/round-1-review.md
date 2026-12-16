---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/smoke_broker_test.go:57
    summary: The short keep-warm cap drops from 5 s to 3 s with no measured time-to-answer, though the same file says the cap bounds each broker answer and that an operation of a fifth of a second passes 5 s under load.
    fix: "Ground the 3 s value in a measurement on the branch's own tree. Run `lym gate test --tier 2 ./internal/creelcli` while another tier2 package runs, then read from the daemon log or the step output how long the caller role's brokered `shuttle run` takes to get the broker's answer naming the run (steps 2, 3 and 10 of `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`). Record that figure and its load in the `brokerKeepWarmCap` comment at `internal/creelcli/smoke_broker_test.go:54-57`. If the figure leaves less than about 1 s under the cap, raise `brokerKeepWarmCap` to the smallest value that clears it, and say in the change description that the package's 59.4 s run-alone time grows by about five times the increase (the flow waits out this cap about five times). Unverified: how long a brokered start's answer takes under a loaded tier2 run. No loaded run of the new flow is recorded."
---

## Ground truths

- The fasit is the board entry under `## Goal` of `_lym/discussion/decision-record.md`. It has no `Added after Discussion` entries, no `## Rulings` section, and the directive declares no PATTERN changes.
- The review range is `102fecdc8030a19c0aa7860fc5d5e6ff9e027c7b..HEAD`, two commits: `2df4f40` (one flow) and `ef644f9` (tier0 folds).
- The verify gate ran tier1 only, which skips the new tier2 flow (`_bolt/.lym/gate/runs/20261216T140447Z-tier1-1633918.log`: `--- SKIP: TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`).
  I ran `lym gate test --tier 2 ./internal/creelcli` on this tree.
  Log `_bolt/.lym/gate/runs/20261216T140802Z-tier2-1674867.log`: 176 passed, 0 failed, 2 skipped (the llm-tier tests).
  The package took 59.367 s; the flow took 55.59 s, of which the merge step took 25.35 s and the git step 6.47 s.
  The acceptance bar, within 60 s alone with no `package_budget_exempt` entry, is met, with 0.6 s to spare.

### [MEDIUM] The 3 s short keep-warm cap has no measured margin

**Location:** `internal/creelcli/smoke_broker_test.go:57`

**Issue:** Steps 2, 3 and 10 assert that a tented `shuttle run` exits at the short cap with output naming `lym shuttle join` and the run's id.
That holds only if the broker's answer naming the run arrives before the short cap ends.
The constant's neighbour comment (`:58-60`) states that the cap "also bounds each broker answer", and that "a brokered commit that takes a fifth of a second on an idle machine passes 5 s under a loaded test run".
The diff shortens that cap to 3 s, the change description justifies the value by reasoning alone, and the only run of the new flow ran the package by itself.
Shortening the cap through its config and stamp seam is the way the goal asks to cut a keep-warm wait.
What is missing is the evidence that 3 s still clears the answer under load; a test that passes only most of the time is a defect.
The package's 0.6 s budget margin is the reason a larger cap is not free: each extra second costs about 5 s over the flow.

## Focus directives

- Shared flow (focus 1): the merge-task and Master reset steps (`checkGatedKindsRunOnTheHost`) and the git-shim steps (`checkGitReachesTheHostThroughTheShim`) run as subtests of the one broker test, over one hub, one `approveTenter`, one `approveHostGitPolicy` and one `startBuiltDaemon`.
  Every subtest of the old merge and shim rigs is present with unchanged assertions.
  The one changed assertion, served stage and commit counts, became a difference from the count before the step, which is no looser, since the log now holds earlier steps' lines.
  The tier2 run above shows every step passing.
- Folded tests (focus 2): each of `TestGoClient`, `TestHubTenting`, `TestHookVerbDecisions` and the `AFailedReadIsRefusedWithAWayForward` subtest keeps every table row and assertion of the tests it replaced, and each subtest name states what it checks.
- Fixed waits (focus 3): the cap is shortened through its existing seam (F1), and `awaitPane`'s tick goes from 1 s to 200 ms under the same deadline.
  Neither lets a step pass without the waited-for behaviour, because every wait still ends on its check.
- Dropped measurements (focus 4): `TheShimsFigures` logged two medians.
  It also checked that the shim resolves first on PATH and that the daemon served one commit per timed run.
  The first git subtest's served-stage and served-commit differences hold both, and `internal/gitshim/run_test.go`'s `TestRun_RunsTheHooksAndForwardsOrPasses` plus the scratch-repository subtest hold the pass-through path.
  The remaining `t.Logf` calls in the package are failure diagnostics, not measurements.
- Pattern backgrounds (focus 5): both end-to-end paragraphs name the new test and step functions. A repository-wide grep finds the old names only in measurement TSVs under `docs/research/speed/`.
- Acceptance and isolation (focus 6): no `package_budget_exempt` entry names `internal/creelcli`.
  The shared setup sits in the rig constructor `newBrokerHub` and the top-level test.
  It does not sit in `smoke_helpers_test.go`, which the focus line names, but that file holds the generic smoke hub, and the broker rig was always in `smoke_broker_test.go`.
  Between steps, the git step starts from the branch Master's reset left.
  Its `commit -am` and hook checks hold there, and deferred restores undo each subtest's HEAD and origin changes.

## Rejected

- Commit `2df4f40` says the shim's figures "asserted nothing", though `TheShimsFigures` held two assertions: rejected as a finding, because the change description states those checks precisely and where they are still held, and the rubric's claim rules cover agreement or improvement claims, not this.
- The `brokerLoadedCap` comment's "passes 5 s" figure: rejected, since it is an observed commit time whose measured case the diff does not change, not the short cap's old value.
- `reedOf` caching an engine whose `Down` cleanup ran with the merge subtest: rejected, because no later step asks for those pairs' engines; latent only.
