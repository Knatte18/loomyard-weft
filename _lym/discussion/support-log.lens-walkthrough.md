```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision run end to end on one case, checking each step gets the input the step before it produces.

**Findings**

1. **MEDIUM — D8 triage, verb start versus the dobby's settle.**
   - Case: at `full` the dobby hands a `[dobby triage]` line to the module, and the module runs `lym board triage start`.
   - D8 says "the dobby settles the agent's conclusion as today". Today the settle works only because the dobby wrote `TriageAgentState` into its own state record when it started the agent: `startTriageAgent` records it, and `concludeTriageAgent` and `settleTriageAgent` read it.
   - An agent started by a separate verb process leaves no such state, so nothing settles it and its hand-ons never come back.
   - Intake does not have this gap: `concludeIntake` reads `intakeagent.ReadRecord`, which the verb writes.
   - Fix: the record must say the verb writes a triage record the dobby reads, the way the intake record works, and that the dobby stops keeping its own in-state entry.

2. **MEDIUM — D6 against D4 and D8, release offers.**
   - D6 says the module acts only on a `module` verdict and sends any other verdict to the orch as at `halts`.
   - `release-draft` at `full` is `orch` in D4, yet D8 has the module offer drafts there.
   - Under D6's rule the module never offers: the `orch` verdict sends the item on, and at `halts` the cell is `operator`, so no offer goes out.
   - The purpose of D8's release step is missed.

3. **MEDIUM — D7, board polling.**
   - D7 says the module reads the board only when a line or a due timer asks, and "needs no board polling".
   - Release offers are triggered by no dobby line. A new draft is found only by reading the board, and today's module reads it at every tick for the quiet window.
   - So in practice the module runs `lym board list` as a child at every probe tick, which D7's claim and rationale deny.
   - Fix: state that cost and bound it, for example read only when the board's revision changed.

4. **MEDIUM — D8 tidy, removal moved from the agent to Go.**
   - Today, with `remove_notes` set, the agent itself runs `lym board remove`, and its stencil enforces the guards: kind `note` only, never a Sketch, a parked entry, one with `outsider_text` or one with `recur`, and never a partly done note.
   - Under D8 the module removes each note "the report lists". But the report is prose the dobby posts to the orch, and it has no machine-readable removal list for Go to parse.
   - The guards also have to move into the module, and D8 states none of them.
   - As written, the module has no input it can parse, and nothing keeps it from removing a Sketch or a parked note.

5. **MEDIUM — D10, cells for rows folded into `note-to-task`.**
   - The reinterpretation drops cells "whose row … no longer exists".
   - Case: a hub has `task-from-note@full: operator`, which today keeps note-to-task work off the orch.
   - The cell is dropped, `note-to-task@full` reads `module`, and lym now triages, makes and releases tasks the operator had kept for themself.
   - That widens what lym does without the operator. A cell on one of the folded rows should carry over to `note-to-task`, keeping the strictest verdict.

6. **LOW — D3, hard cap with a held round.**
   - The `HardCapOperatorAlone` seam in `loomcli`'s wiring is fed by `accept-held` (held means the round goes to the operator alone).
   - D3 removes `accept-held` but does not say who takes a round still held at the hard cap after the extra round. Presumably the parent, but it is unstated.

7. **LOW — D10, `run_settings` values.**
   - A task whose `run_settings` hold `{"drift":{"judge_ask_parent":false}}` was asked at `halts` and `full` anyway, since the row forced the ask on.
   - After the change that value applies and the judge stops asking the parent.
   - D10 rewrites config layers and stored `off` only, not this.

8. **LOW — D6 and D7, the fallback sender and the dobby's own intake step.**
   - "Sends the item to the orch as at `halts`" does not say whether the fallback goes through the relay, signed `RELAY`, or through the module's own client.
   - D7 and D8 do not say that the dobby's own timed `intakeStep` goes once the module takes the timer. If it stays, the two race, and the verb's refusal while a strand is live is the only guard.
   - D7's list of handed lines leaves out the triage agent's settle and hand-on lines, which D8 says the module mails.

**Walkthrough list**

| Decision | Case | Purpose met? |
| --- | --- | --- |
| D1 | Template default and an unread level read as `halts` | Yes |
| D2 | A `halts` run's idle stall goes through nudge, piecer, chase and knock-off; a clean round past its budget is accepted | Yes; the knock-off path depends on `stall-watch-fixes` landing first or second, as Constraints notes |
| D3 | A held round at `halts`: the orch accepts and reports | Yes, except finding 6 |
| D4 | A `task-from-note` style triage at `full` reads `note-to-task` as `module` | Yes; release fails per finding 2 |
| D5 | A question at `halts` is routed to the relay and goes to the answerer; a stale tick record sends it straight to the orch | Yes |
| D6 | Wired at `full` and not at `halts` | Yes, except findings 2 and 8 |
| D7 | Triage line handed in-process | Yes; release timer, finding 3 |
| D8 | Triage, finding 1. Intake: the verb writes the record and `concludeIntake` reads it, so yes. Tidy, finding 4 | Partly |
| D9 | No module stall step | Yes |
| D10 | A beam layer holding `off` becomes `halts` | Yes, except findings 5 and 7 |
| D11 | Two-state toggle; the level scan drops `off` | Yes |
| D12 | Glossary lines | Yes |

**Tool calls**

- I read `internal/dobbyengine/triageagent.go` and `tidy.go` function and comment lines, to see how the dobby starts and settles the triage and tidy agents. My context had only the subagent summary.
- I read the intake conclusion's record lookup and the board-tidy stencil's removal step, to check whether a verb-started intake is concluded and what guards the removal carries. My context did not have them.
