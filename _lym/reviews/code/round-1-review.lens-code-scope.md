```yaml
lens: code-scope
outcome: reported
```

Task: as the code-scope fork, trace each change in the diff to the Goal point or Added-after-Discussion entry that asks for it, and list each decision with the changes that build it.

**Decisions**
- G1, D2 minus its settings bullets: the run-machinery rows go (arbiter, landing-rerun, the stall chain, knock-off, autonomy-route, answerer-start, held-round-hold, beam-drained, file-recurring), each mechanism runs at every level, and `stopclass.Settle` takes no level.
- G2: orch-wake, discussion, raddle-proposal and drift-judge stay.
- G3: D9 whole.
- G4: D3's run-stop rows and every accept-held branch go, `held` leaves the verdict set, and orch-role.md states the one rule.
- G5: the removed rows join `removedAutonomyRows`.
- G6: D3's halt classing (`RefusalOperatorApproval`, the `refusedStart` mark, the `Refusal` field and envelope key, operator-step ahead of the tackler, the classOf and checkStart rows); the operator-step knock-off carries its way forward whole, with the hold-lift and resume commands.
- G7 (Takes): stall-watch-fixes and piecer-hold-own-run are carried onto D2, and the tented-start git-policy refusal takes the mark.
- G8: docs, stencils and pattern text that name a removed row are corrected.
- A1: F25/D8. A2: operator-only steps at full reach the operator. A3: F13.

**Per change**
- stopclass rows and `Settle` level removed, `VerdictHeld` and the held overrides removed → G1, G4.
- arbiterstop: level, `RoundHeld`, `AwaitsOperator`, hand-back gate and `RuleBudget`/`ExtraRoundOpen` level removed → G1, G4.
- shedarbiter: prompt drops autonomy and rulings, prompt-order test added → G1, A3.
- shedrecipe/shedadapters: `blocking_escalates` defaults true, hooks and operator-alone mark removed; the `escalationfacts` compat read → G1, G4. Recipe spec, verify stencil and loomengine reinterpret text → forced.
- loomcli `circling.go`: accept-held refusal and hard-cap-extend gate removed; wiring hooks removed; help text now says "parent" → G4, G1.
- landingshed `FixReviewOpenFindings` removed → forced by G4.
- sheddriver: autonomy, `AwaitsOperator` and the landing-rerun level gate removed; `Refusal` field, `awaitsApproval`, classOf row → G1, G6.
- shedverbs envelope `refusal` key, shedengine `RefusalOperatorApproval` and `WriteFailedStop` refusal → G6.
- shuttleengine `refusedStart` and `checkHostGit` marks; tenting `ErrHostGitNotApproved` → G6, G7.
- shedtransient doc wording → forced by shuttleengine now importing shedengine.
- dobbyengine knock-off, nudge, piecer and recurring level gates removed; the stallchain flow test → G1, G3, G7.
- dobbyengine `OperatorStep` and `operatorStepWay` in the knock-off line → G6.
- dobbyengine `removedAutonomyRows` → G5.
- dobbyengine config, template and doc comments → G8.
- autonomyengine: route, answerer and held-round gates removed, `verdictOf`, chase-relayed stencil removed → G1, G3, G4.
- autonomyengine `operatorHoldNote` (the hold names the operator's step) and `RunStatus.Error` → no Goal point; see F2.
- beamcli: Direct posts and stamps removed, `runAutonomyLevels` rename, test rename → forced by G1 (autonomy-route).
- beamcli autonomy help text → G4.
- orchroute route gate → G1. pawlengine `Autonomous` → G1 (beam-drained).
- hubview and viewcli `Level` removed, operator-step circling actions removed → G1, G4 (Exports).
- battencli, envkit, wiring seam lists, file-length ratchet and import allowlists → forced.
- contracts/orchrole: `orch-role.md` Settling section → G4. role-run-calls design question → G4. role-beams and role-chases → G1, G8.
- role-run-calls: the "ask the operator for that run" option for a whole tmux-tier run is dropped → no decision; see F1.
- Autonomy stencils: answerer and kind-chase → G1, G8. kind-run-notice loses its scope-note class → G4. verdict-held and chase-relayed deleted → G4, G3. verdict-info → forced.
- `autonomy-kind-gate-hold.md` rewritten with new gate-slot rules → partly forced (the old text was the held-round rule); its new instructions trace to nothing; see F3.
- Bouncer stencils (decide-operator removed, decision and escalation text) → G4. Loom arbiter template → G1, G4, A3. Piecer template → G1. Shed driver template → G6.
- docs/overview.md, glossaries, PATTERN.md and `pattern/` → G8.

**Per decision**
- G1: built (stopclass, arbiterstop, shedarbiter, shedrecipe/shedadapters, sheddriver, dobbyengine, autonomyengine, orchroute, pawlengine, hubview).
- G2: rows kept.
- G3: built (dobbyengine chain, autonomyengine chase stencil removed).
- G4: built (circling.go, the `VerdictHeld` removal, `orch-role.md`).
- G5: built (`autonomycells.go`, all removed rows plus `deploy`).
- G6: built (shedengine, shuttleengine, shedverbs, sheddriver, dobbyengine `chaseline.go`).
- G7: built (stallchain test, knock-off at every level, tenting).
- G8: built.
- A1: about D8, outside this part's Delivers; no change expected, none made.
- A2: built through G6 and the module hold. The user note is run-relay-split's, so its absence is no finding.
- A3: built (`TestPrompt` order check, arbiter template).

**Findings**
- **F1 — MEDIUM, scope.** `contracts/orchrole/role-run-calls.md:22-23`: the change drops "ask the operator for that run" from the rule on calls that need a whole tmux-tier run. This removes the orch's path to get the operator to run it, and no Goal point asks for that. Evidence: diff `003-contracts-orchrole.diff:145-148`. Fix: restore the operator option, or leave this line unchanged.
- **F2 — LOW, scope.** `internal/autonomyengine/held.go` (`operatorHoldNote`) and `internal/autonomyengine/module.go` (`RunStatus.Error`): the hold's reason now names the operator's step read from the run's status. The Goal lists the operator-step class and the knock-off's way forward, not the hold note's wording. The hold itself traces to the removed held-round-hold row. Evidence: diff `014-internal-autonomyengine-part1.diff:385-405` and `:100-131`. Fix: keep the halt-only note, or have the parent record the step-naming note as in scope.
- **F3 — LOW, scope.** `contracts/stencils/autonomy/autonomy-kind-gate-hold.md:1-5`: the held-round text had to go, but the replacement adds new orch instructions for a gate slot held past its bound (read the processes, end the one that hangs, tell the agent through creel, hold the run). No decision asks for those instructions. Evidence: diff `005-contracts-stencils-autonomy.diff:38-51`. Fix: replace the fragment with a neutral description of the gate-hold notice, or take the rules from existing role text such as `orch-role.md:159`.

Tool calls: none; I made no throwaway repositories.
