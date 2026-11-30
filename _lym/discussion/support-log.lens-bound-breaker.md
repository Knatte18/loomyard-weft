```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every bound, guard, ordering promise and code claim in the decision record and support log.

**Findings**

- **BLOCKING, D4: an arbiter that is still starting reads as missing.**
  - `Runner.StartGated` calls `start`, which "persists run.json. It then blocks on the new *Run's awaitStartup before returning it" (`internal/shuttleengine/run.go`). Under D2's order, `strand_guid` stays empty in `attempt.json` until the provider is past startup.
  - Startup includes the skill-load turn, which on an API error waits from 30 s doubling to 5 minutes (PATTERN-reed-panes, "An API error holds the prompt"; `loadturn.go` in PATTERN-daemon-wakeups). Two failed loads therefore pass the 3-minute bound while a live driver still holds the run and will spawn the arbiter.
  - D4 then chases at once, telling the orch "the arbiter is missing and the halt is yours". The orch's resume or goto then races the driver, which is still inside `Judge`.
  - Possible fix: require no live driver lock as well, or read shuttle's `run.json`, which `start` persists before it blocks.
- **BLOCKING, D8: no declared-wait exemption, so waits turn into severe posts.**
  - A run that waits by design is in the running state with its status unchanged for hours: PR-Review waiting on the operator (role-autonomy: "Autonomy leaves a run's pull request to the operator"), Finalize's batch wait, or a run parked on a pending dependency.
  - D8 chases each of these once the row bound passes. Under `full`, D9 then posts it as severe to the operator's phone one interval later, against "only a severe halt reaches them".
  - D5 and D6 exempt waits; D8 does not.
- **MEDIUM, D7: the budget it names is the wrong one.**
  - `gateslot` `TimeoutMin` is "the minutes the build may run once its slots are held" (`internal/gateslot/config.go`, BuildStep). It is the shared build step's timeout, not a gate run's or a tier's.
  - The tiers run after the build under the same held slots. Any gate whose tiers outlast build timeout plus `beam.halt_chase_min` is chased, and under `full` posted as severe.
  - D7 never says which budget a whole gate run or a verify has.
- **MEDIUM, D12 and D10: under `true` or `false` nobody delivers the intake report.**
  - D10 has the orch run `lym board intake start` on the operator's ask. D11 and D12, where the dobby reads the report and mails the orch, run only under `full`.
  - Under `true` or `false`, nothing returns the agent's report to the orch, yet `contracts/orchrole/role-intake.md` keeps "handle the report's `failed` lines".
  - Possible fixes: the verb waits for the report, or D12 runs whatever the level for an agent the verb started.
- **MEDIUM, D5: it would chase halts that belong to the operator.**
  - D5 chases a halt with "no `settle:` stamp the existing chase already covers". The existing chase covers only `settle: orch`.
  - A `settle: operator` halt therefore qualifies. Lym already posted it as severe, and the orch "never relay[s] it", yet D5 sends the orch a chase and, under `full`, a second severe post.
- **MEDIUM, D13 and D14: issue text from GitHub reaches autonomously started work with no trust bound.**
  - Issue text becomes a bug note through the intake agent, the note is mailed for triage, and the orch starts a darn light task over it with no operator step.
  - The record names no bound on who may author an issue that ends in an auto-started run, so text an outsider writes flows into an agent's task body.
  - The Security part of the interview was skipped.
- **LOW, D6 and D9: one cause can produce two chase lines.**
  - An agent that asked its parent through creel with `--expect-reply` and ended its turn is idle, with no Go-side wait live.
  - The existing question stall and the D6 idle stall both fire, so the same cause gets two lines.
- **LOW, D4 and the existing dead-driver kind: two lines for one dead driver.**
  - An attempt past its deadline after its driver died matches D4's "deadline passed, no live strand" and, once past the respawn cap, the existing dead-driver kind. The orch gets two chases.
- **LOW, D8: two wording problems.**
  - D8 says "the median active seconds of the phase". `TimingRun`'s comment says the phase parts are "the row intervals less that sleep by phase": sleep is removed, but net waits and paused time are not. So the median is not active time, and phases holding waits inflate it.
  - "Its status has not changed" is ambiguous: the status file is rewritten for activity and notices, which would keep resetting the clock. The record does not say which field counts.
- **LOW, D8: the fallback is the normal case after a deploy.**
  - The dobby re-execs on every binary change. A re-exec loses the in-memory medians, so the "keep previous medians" fallback becomes the 180-minute bound after each deploy whose recomputation fails. It also reruns the git archive reads on every deploy.
- **LOW, D13: losing the dobby state record drops notes from triage.**
  - The watermark and the mailed set live in the dobby state record, under `.lym`, which is a cache a fresh machine starts without. A prime owner moving to another machine, or a lost record, resets the watermark to "now".
  - Bug notes filed between the old watermark and the reset are then never triaged.
- **LOW, D10 and D11: the one-agent guarantee has a race.**
  - "Refuses while an intake agent is live" is check-then-spawn with no lock, so a dobby tick and an operator-asked `start` can both pass the check.
  - The result is harmless, per `contracts/orchrole/role-intake.md`, but D11's "one intake agent at a time" bound does not hold as stated.
- **LOW, D15: the guard leaves releases open.**
  - The task guard catches creation and promotion. An intake strand could still release an existing task with `set-status` null, which the dobby would then start; only the stencil's prose forbids it.
- **LOW, D3 rationale: the reason given is wrong.**
  - It says "an awaiting escalation is not binary-eligible today". In fact the rule table puts the case "awaiting review escalation: the arbiter decides" before `binaryEligible(stop) && facts.BuildChanged && !facts.HandedOver` (`internal/sheddriver/driverules.go`). The awaiting stop never reaches the hand-over rule whether or not it is binary-eligible.
  - The conclusion holds; the stated reason does not.
- **LOW, D3 scope: other judges hit the same refusal.**
  - The tackler and the other judges spawned through `sheddriver/agentshuttle.go` also render board stencils and would hit `NewerBoardCopyError` the same way. D3 covers arbitrate only, and the record says nothing about the others.

**Claims attacked**

- D2, render before record, so no spawn is spent on a render failure: held. A `Shuttle.Start` failure still spends a spawn and leaves an empty guid, which D4 is meant to catch.
- D3, the bound to `NewerBoardCopyError`, the same-build re-hand-over check, and an unreadable on-disk build: held. Its rationale is wrong, as above.
- D3, a successor reading an empty attempt left by an older version: held from the first build that carries D2.
- D4, the 3-minute empty-guid bound: broken (startup blocks while the guid is empty).
- D4, the deadline branch: held, but it duplicates the dead-driver chase.
- D5, the settling-action exemptions: held. D5's "no stamp the chase covers" condition: broken (`settle: operator`).
- D5, a held run: held, since paused takes precedence over halted in runfsm.
- D6, the wait-mark rule of PATTERN-reed-panes: held, because `waitLive` is a Go-side wait, not the wait mark. Duplicate lines with the question stall: LOW.
- D7, the budget source: broken.
- D8, the wait exemption: broken. The meaning of "active", the trigger field, and the fallback after a re-exec: LOW.
- D9, the restart dedup and the pause hold: held. Severe posts for heuristic stalls are amplified by the D7 and D8 breaks.
- D10 and D11, one agent at a time: weak (race).
- D12, the report under every level: broken.
- D13, the once-only mail and the watermark: weak (state loss).
- D14, the prose-only bound: held as stated. Trust bound on issue authors: missing.
- D15, creation and promotion: held. Release: open.
- The Constraints' root-cause evidence: not re-attacked, since it matches the subagent's log trace.

**Tool calls**

- Grepped `BuildChanged` and `HandedOver` in `internal/sheddriver/driverules.go`, to check D3's claim about awaiting stops; my context held only the facts struct.
- Read `Runner.StartGated` and `start` in `internal/shuttleengine/run.go`, to check when `strand_guid` exists relative to startup; my context lacked shuttle's start order.
- Grepped `internal/dobbyengine/runnotice.go` for what "wait live" reads, to test D6 against the rule that the wait mark is display only; I had only the subagent's summary.
- Read the `TimeoutMin` span of `internal/gateslot/config.go`, to check the budget D7 names; I had only the subagent's one-line gloss.
- Read the hand-over rule's place in the rule table in `internal/sheddriver/driverules.go`, plus a grep of the gate timeouts, to settle the D3 claim and D7's alternatives.
