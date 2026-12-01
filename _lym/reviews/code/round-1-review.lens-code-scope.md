```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points and `Added after Discussion` entries of `_lym/discussion/decision-record.md`, the answer key being a decision record alone.

**Per change → decision**

1. **Wait-loop hold at a false switch.** Built by `limitAction`, `switchAccountAtLimit`'s `limitWaits` branch, the `wait.go` `limitWaits` case, `advanceUsageLimitWait`, `restoreUsageLimitWait` and `usageLimitResumeLine`. It traces to the Goal "at both sites… switchAccountAtLimit… held without counting or re-sending… re-sent once".
2. **Load-turn hold at a false switch.** Built by `switchAtLoadLimit` returning an action, `takenAtLimit`, `loadTurnWatch.usageLimitRead`, `endLoadLimitWait`, `limitWaited`, and the `loadSkillTurn` sleep cap and retype. It traces to the Goal "switchAtLoadLimit (which leaves it to the load hold)".
3. **Wait end.** `usageLimitWaitEnd` (stated reset, or the fallback, capped by `usageLimitWaitCap` at seven days) traces to the Goal "until the limit's stated reset or usageLimitFallback after it, never later than seven days".
4. **Fallback moved.** Moving `UsageLimitFallback` into shuttleengine traces to Takes: "usageLimitFallback… may… move into shuttleengine". The `claudeengine/accountswitch.go` hunk and its test are forced by that move.
5. **Waits kept on the run.** `RunState.UsageLimitWaits`, `UsageLimitWait`, `RunState.UsageLimitWaitWithin` and `Runner.UsageLimitWaitWithin` trace to the Goal "records each wait where its caller reads it" and to Exports.
6. **Run deadline excludes the wait.** `observePause` adds the wait intervals, and the `run.go` `deadline` comment changes with it. Traces to the Goal "the run's deadline does not end it".
7. **API-error watch adjustments.** The decrement of `apiErrorWatch` errors and `handledOffset` traces to "without counting". The `apierrorretry.go` and `shuttleengine/doc.go` comments are forced docs.
8. **Wait ends at a turn start.** `endUsageLimitWaitAtTurnStart` ends the wait with no send when the session takes up a turn itself. No goal point names this, but it is forced by "re-sent once": a send into a running turn would be a second turn. Traced as forced.
9. **Tackler.** `extendDeadline`, the re-entry marker check, `sheddriver.AgentShuttle.UsageLimitWaitWithin`, `RunnerShuttle`, the doc and the tests trace to the Goal "sheddriver's tackler (beside extendDeadlineByPausedTime, the marker check on re-entry included)". The re-entry check now also adds paused time, which is forced by folding both extensions into one function before every check.
10. **Arbiter.** `extendDeadline`, the re-entry extension, `concludeWait`'s re-attach loop, the `attach` extraction, the doc, the tests and the `priorAttempt` fixture change trace to the Goal "shedarbiter's call".
11. **Dobby.** `agentDeadline`, the describe and tidy checks, the `AgentShuttle` method, `beamcli` `runnerAgentShuttle.UsageLimitWaitWithin`, the doc and the tests trace to the Goal "dobbyengine's describe and tidy strands".
12. **Gate fixer.** `UsageLimitHolder`, `holdAtUsageLimit`, `newestTurnEnd`, `usageLimitWaited`, the Await timeout, the doc and the tests trace to the Goal "gatefixer's await" and to the added entry "A gate fixer records its usage-limit wait through Runner.HoldAtUsageLimit".
13. **`Runner.HoldAtUsageLimit`.** It and its helpers `updateUsageLimitWaits` and `turnEndLineEnd` trace to the added entry "Runner.HoldAtUsageLimit".
14. **Removed test row.** The removed row `ASwitchAnsweringFalseSendsNoReedOpAndLeavesTheRunAsItWas` and the renamed load row are forced by change 1 and change 2, since the behaviour they pinned changed by decision.

No change traces to nothing.

**Per decision → changes**

- **switchAccountAtLimit site waits:** changes 1, 3, 6, 7 and 8.
- **switchAtLoadLimit site waits:** changes 2, 3 and 6.
- **Another limit starts another wait:** changes 1 and 2 (a new `beginUsageLimitWait` per limit).
- **The deadline does not end the wait; a stop or pause does:**
  - The deadline part is built by change 6 and `endLoadLimitWait`.
  - The stop part is built by the liveness check during the wait and the load loop's per-poll status read.
  - The pause part is not built (finding 2).
- **The run records each wait where its caller reads it:** change 5.
- **Tackler, before every check, re-entry included:** change 9.
- **shedarbiter call:** change 10.
- **dobby describe and tidy:** change 11.
- **gatefixer await:** change 12, only partly built (finding 1).
- **Orch watcher keeps its own wait:** no change, as asked.
- **Exports: a duration within an interval beside paused time:** change 5.
- **Added, accounts registered per hub; every session shows the account line; old account keys read as absent; account resolved anew on takeover:** no change. These amend decisions this part's Goal does not deliver (D1, D4, D5, D7 and D10 belong to other parts of the project; this entry delivers D9 only), so the missing changes are no finding.
- **Added, Runner.HoldAtUsageLimit:** changes 12 and 13, partly unbuilt (finding 1).

**Findings**

1. **MEDIUM, design.**
   - Location: `internal/websterengine/planfixer.go:217`, `internal/websterengine/verifyfixer.go:265`.
   - Summary: the added entry's "gatefixer.Await calls it [HoldAtUsageLimit] on a usage-limited newest turn end before classifying the fixer dead" is not built for webster's fix-plan and fix-verify fixers.
   - Evidence: both build `gatefixer.Deps` without a `Starter`. `holdAtUsageLimit` (`internal/gatefixer/await.go:137-139`) then holds nothing, so a usage-limited fixer there is still classified `DeadReasonAsking` at once. No wait is recorded either, so the timeout extension at `await.go:89` has nothing to add.
   - Contrast: the hold reaches only the `loomcli` and `gatecli` `NewStrandFixer` paths, whose `Starter` is the runner.
   - Fix: pass the runner, as a `Starter` with the capability, into those two `Deps`, or make the hold independent of `Starter`.
2. **LOW, scope.**
   - Location: `internal/shuttleengine/usagelimitwait.go:162-169` (`advanceUsageLimitWait`) and `:235-246` (`HoldAtUsageLimit`).
   - Summary: the Goal says "the run's deadline does not end it, a stop or pause does", and D9's Bound says "a stop or pause of the run still ends it". A pause does not end the wait in the diff. `advanceUsageLimitWait` only defers the re-send while `run.covered`; the wait itself goes on. `HoldAtUsageLimit` ignores the pause entirely and re-sends through `r.Send` at the reset.
   - Evidence: the diff's own `shuttleengine/doc.go` hunk says "a stop or a pause still acts during it", which is weaker than "ends it".
   - Fix: end or suspend the wait on a covering pause as the Goal states, or have the parent rule that deferring the re-send is what "a pause ends it" means.

Tool calls:
- `grep` of webster's `Starter` fields and wiring in `internal/websterengine` and `internal/webstercli`: to learn whether webster's fixer awaits reach a `Starter` with the capability. The manifest listed only the `gatefixer.Deps{` sites, not their fields.
- `sed` of `internal/websterengine/planfixer.go:210-235`, `internal/websterengine/verifyfixer.go:258-285` and `awaitFixerStrand`: to read the `Deps` those awaits pass. My context held only their line numbers.
