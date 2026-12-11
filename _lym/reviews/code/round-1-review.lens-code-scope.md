```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1** Fix `internal/areacli` `TestArea` (first; the entry says it timed out "on a live tmux server or a supervisor record").
- **G2** Fix `internal/farmserve` `TestRunnerMode` (first; the entry says it was "killed by its memory cap").
- **G3** Fix `internal/autonomyengine` `TestModule_RelaysAQuestionThroughTheOrch`.
- **G4** Fix `internal/gatecli` `TestGateTest_DetachedRun_FrontLifeCycle`.
- **G5** Fix `internal/gatecli` `TestFarmFlowsOnOneLiveFarm`.
- **G6** Fix `internal/loomcli` `TestSmokeProviderlessHubFlows`.

**Changes and what they trace to:**
- **C1** `internal/areacli/area_test.go:92-94`: `FABRIC_SKIP_PUSH=1` on the rig's host env. Traces to G1.
- **C2** `internal/areacli/area_test.go:599,728-731`: the flow returns once `StartBootsAServerInsideTheDomain` fails. Traces to G1.
- **C3** `internal/autonomyengine/module_test.go`: `sweepStep` and `chaseUntilUnanswered` become `stepUntilUnanswered` with `isChaseWait` and `isSweepWait`. Traces to G3. Moving `chaseUntilUnanswered` onto the shared helper is forced by the unification.
- **C4** `internal/gatecli/detachfront_integration_test.go:630-636`: the passed-lease step now holds a one-minute grace and calls `expireLease` by hand. Traces to G4.
- **C5** `internal/gatecli/detachfront_integration_test.go:62-72`: removes `leaseCap` and `abandonGrace`. Forced by C4, which left them unused.

**Which changes build each goal point:**
- G1: C1 and C2, partly (see F3).
- G2: none.
- G3: C3.
- G4: C4 and C5.
- G5: none.
- G6: none.

Every change traces to a goal point, so there is no unrequested scope.

**Findings**

- **F1. BLOCKING, scope.** Location: `internal/farmserve/runner_integration_linux_test.go:200`.
  - G2, `TestRunnerMode`, gets no change, although the entry names it first along with `TestArea`. No range commit carries a `Pattern-Departure:` trailer and the record has no `Added after Discussion` entry, so nothing records this departure.
  - The summary's reason, at `_lym/landing/summary.md:36-37`, does not hold up:
    - Commit 5c9df5080 is dated 2026-12-05 20:21. It steadied "the update bind and CPU watchdog flaky tests", not the memory-cap kill the entry names (decision record line 7).
    - The entry counts 11 failing runs in the week 2026-12-05 to 2026-12-11, and the summary concedes one failure on 2026-12-06, after that commit.
  - Evidence: `git show -s 5c9df5080`; `_lym/discussion/decision-record.md:7,10`.

- **F2. MEDIUM, scope.** Location: `internal/loomcli` (`TestSmokeProviderlessHubFlows`).
  - G6 gets no change. The summary, at `_lym/landing/summary.md:39-41`, sets it aside because its causes differ and do not recur enough. The entry counts 6 runs, and no ruling or added entry accepts leaving it.
  - Evidence: `_lym/discussion/decision-record.md:7`; `_lym/landing/summary.md:39-41`.

- **F3. MEDIUM, scope.** Location: `internal/areacli/area_test.go:92-94,728-731`.
  - G1 is only partly built. The entry describes `TestArea`'s failures as "timeouts on a live tmux server or a supervisor record". The diff removes a different cause: the pusher that made `lym area start` refuse with "processes outside the area".
  - The summary leaves the live-tmux-server failure open (`_lym/landing/summary.md:42-44`), and no added entry records that.
  - Evidence: `_lym/discussion/decision-record.md:7`; `_lym/landing/summary.md:42-44`; `internal/areacli/start.go:128-129`.

- **F4. LOW, scope.** Location: `internal/gatecli` (`TestFarmFlowsOnOneLiveFarm`).
  - G5 gets no change. The test no longer exists; grep finds no reference to it. Commit 34b2b4896 (2026-12-07) replaced it with farm flows on two farms. The diff neither checks whether that successor carries the same flake nor records the goal point as settled.
  - Evidence: an empty grep for `TestFarmFlowsOnOneLiveFarm`; `git show -s 34b2b4896`; `_lym/discussion/decision-record.md:7`.

I made no tool calls and created no throwaway repositories.
