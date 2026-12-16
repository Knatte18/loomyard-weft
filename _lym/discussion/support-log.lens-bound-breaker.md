```yaml
lens: bound-breaker
outcome: reported
```

The lens found one BLOCKING and four MEDIUM findings, plus three LOW, all against D8, D10, D6, D2 and D5. Each finding below gives its counterexample. Claims that held are listed at the end.

**BLOCKING — D8: the dobby cannot settle a triage agent that `lym board triage start` started.**
The record says the verb starts the agent "the dobby starts today" and the dobby "settles the agent's conclusion as today".
- `startTriageAgent` in `internal/dobbyengine/triageagent.go` keeps the live agent in the dobby's state record (`s.TriageAgent = &agent`).
- It is handed the dobby's own triage memory: the level, the listed notes and the fresh and due marks.
- `concludeTriageAgent` settles only the agent that `current.TriageAgent` holds, and `settleTriageAgent` moves the line's notes into the triage memory.
- A separate `lym` process the module starts has no access to that state record or that memory.
- Counterexample: the module runs the verb and the agent starts in its own pane. The dobby's record holds no `TriageAgent`, so nothing concludes it. The notes never enter the triage memory, and the next tick's line names the same notes again.
- The verb's "refuses while a triage agent runs" check also reads nothing the dobby wrote.
- D8 must say where the verb records the agent and the marks, and under which lock it and the dobby's own state writes share that record. The other choice is to have the verb ask the dobby to start the agent.

**MEDIUM — D10: a stored `off` is refused today, not read as `halts`, and the record carries only beam and profiles layers.**
- The validator for `beam.autonomy` in `internal/dobbyengine/config.go` checks the value against `beamsetting.AutonomyValues()`.
- A renamed old value is returned as `configengine.MarkInvalid`, with a way forward to write the new value.
- Counterexample: after `off` leaves the values, a worktree's local layer holding `beam.autonomy: off` fails its beam config load until something rewrites it. While it fails, `knockOffs` logs "the beam config does not load; no knock-off post or chase this tick".
- Earlier renames handled this with `carryAutonomyLevels` and `carryAutonomyFull` for local layers, and `carryBeamTaskSettings` and `carryMovedRunSettings` for task `run_settings` (`internal/hubreconcile/reinterpret.go`, `walk.go`). D10 names none of these carries.
- D10's sentence "the per-task lookup reads a stored `off` … as `halts`" conflicts with the existing refuse-with-way-forward rule. It also needs `off` added to `renamedAutonomyLevels`, or the refusal message names no way forward.

**MEDIUM — D6: an `operator` override on a `module` cell has no stated result.**
- D6 sends any non-`module` verdict to the orch "as at `halts`".
- Counterexample: the operator sets `note-to-task@full: operator`. The module then mails the orch every triage line, and nothing tells the orch it may not act. The orch's role text has the rule, but the forward instruction has to carry the `operator` verdict.
- This needs one line in D6 or D3.

**MEDIUM — D8 and D6: a refused verb falls back to the orch on every retry.**
- D6 says "any verb that fails sends the item to the orch".
- Counterexample: a triage agent is still running and the dobby's next due line arrives (a sweep line, say). `lym board triage start` refuses, and the line goes to the orch at `full`. The orch then triages notes the agent is already working, with no stated limit.
- A refusal because an agent is already live should be held or dropped, not handed to the orch.

**MEDIUM — D2: the knock-off condition doesn't match today's code.**
- D2 says "posted to Slack wherever the orch's slack button is on".
- `knockoff.go` reads the button together with the relay's operator to mention (`SlackReach`). It also posts halts the table makes knock-offs, including a `settle: operator` halt at once, independent of any row.
- `stall-watch-fixes` adds the post after the second chase that reads the row.
- Counterexample: button on but no operator registered with the relay. Under D2's wording lym posts anyway, whereas `Reach` would warn instead.
- State the condition as the existing `SlackReach` check.

**LOW — D6: a project-level `full` under a `halts` worktree is not stated.**
The module runs only when the dobby's worktree is at `full`, so a project at `full` under a `halts` worktree never gets the module. Its items go to the orch with nothing said. The record should state this bound.

**LOW — D5: the relay's program name is not stated as a new `internal/agentname` program.**
The new `RELAY` sender must be a program creel stamps and the orch's role trusts. Until the orch's role text names it, D11 drops the module's mail rule and old orch prompts treat `RELAY` mail as untrusted. The second Open risk covers this only partly, so `internal/agentname` should be in the plan.

**LOW — D10: a hub that applies the reinterpretation once can still get `off` again.**
An older lym binary on another machine of the hub can write `beam.autonomy: off` later. The once-per-hub marker means it is not rewritten again, but the walk's per-walk rename that earlier changes used does catch it. Name that rename, since it is part of the carry in the D10 finding.

**Claims that held:**
- `lym creel post` has no program sender.
- `lym board intake start` refuses off the prime's owner machine, and the prime's dobby runs there.
- Clean and held rounds past budget never overlap.
- The three setting keys default to today's `halts` and `full` behaviour, except `judge_ask_parent`, which D2 flips.
- D4's override rule never gives the module a step.
- The 280-character PATTERN cap holds for all three bullets.
- An unread level answering the `halts` cell is safe for module rows.

Tool calls:
1. Grepped `internal/dobbyengine/triageagent.go` and `knockoff.go` to see whether triage agent state lives in the dobby's state record and how knock-off reach is gated. My context had only summaries of both.
2. Grepped the callers of `beamsetting.AutonomyValues` and the carry functions in `walk.go` to find where a stored level is validated and carried. The record's D10 claim rested on these and my context lacked them.
3. Grepped the `run_settings` and local-layer carry functions and read the level validator in `internal/dobbyengine/config.go` to confirm how an old level value is refused today.
