```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked pairs of decisions that act on the same state, and the acceptance criteria and constraints against the decisions they touch.

**Findings**

1. MEDIUM, D6 × D8 (release offers): D6 lets the module act only on a `module` verdict, but D8 has it offer drafts under `release-draft`, which is `orch` at `full`.
   Evidence: D6 says the module "acts only on a `module` verdict. Any other verdict… sends the item to the orch as at `halts`". D4 sets `release-draft` to `full: orch`, yet D8 says "The module offers the orch every other releasable draft". Under D6 as written, the module never runs the offer step. D6 needs an exception for steps where an `orch` cell means the module mails the orch the offer.

2. MEDIUM, D4 × D8 (triage agent release): the agent's release rests on an `orch` cell that names neither the agent nor the module.
   Evidence: D4 and D8 have the triage agent release "where `release-draft` gives the release". At `full` that cell is `orch`, and the agent is started by the module, not the orch. The record does not say whether `orch` on `release-draft` gives the release to the module's triage agent. A `release-draft@full: operator` override is also unclear: it should stop the agent's release, but no rule ties the two.

3. MEDIUM, D6 × D8 (triage start refused): a refused `lym board triage start` sends a duplicate triage line to the orch.
   Evidence: D6 says "any verb that fails sends the item to the orch as at `halts`". D8 has `lym board triage start` refuse "while a triage agent of that worktree runs". A sweep line that comes while an agent runs is refused, so the orch gets a line for notes the running agent may already hold. The orch then triages beside the agent at `full`. The record should treat a "one already runs" refusal as wait or drop, not failure.

4. MEDIUM, D5 and PATTERN-run-relay × D6 and D7: two paths take dobby lines to the orch at `full`, and the record never orders them.
   Evidence: the new `PATTERN-run-relay` text says a dobby line reaches the orch "only the relay". D7 has the dobby hand triage, tidy and intake lines to the module in-process, and the module then mails the orch itself (D6). The record does not say whether such a line goes to the relay first, or bypasses it at `full`. PATTERN-run-relay would need to except the module's lines.

5. LOW, D7 × D8 (tidy report): the module, which is Go, must parse the board-tidy report to remove notes.
   Evidence: today the report is posted to the orch. D8 has the module remove "each" listed note with the commit as its `why`. No decision gives the report a form the module can read. Also, at `full` the tidy agent's prompt must stop removing notes itself now that the cell reads `module`. Today the dobby's `tidyRemovesNotes` gives the agent the remove verb where the row answers `lym`.

6. LOW, D1 × D6 (per-item level vs worktree wiring): an item whose project chain sets `full` under a `halts` worktree has no stated outcome.
   Evidence: D6 wires the module on the worktree's level but asks `Decide` "at the level of the item's entry". In this case the module is not wired, so the item waits for the operator even though its row reads `module`. The record does not state this bound.

7. LOW, D1 × PATTERN-autonomy-table change: D1 changes what an unread level answers, and the new entry text is silent on it.
   Evidence: the PATTERN background says a level that does not read answers "the row's unread verdict", while D1 reads it as `halts`. The background file needs the same change, and the `## PATTERN changes` bullet does not mention it.

**Pairs checked**

- D2 (budget-accept + blocking-escalate) × D3 (no accept-held, orch reports BLOCKING accepts): held.
- D3 (`settle: operator` held by the relay) × D5 (relay hold): held. `RoundHeld`'s accept-held path dies with `held`, which is consistent with D5's bound.
- D2 (knock-off core) × D5 (`[operator] held` Slack line): held. Both are gated by the Slack relay's button.
- D4 (allowed overrides) × D10 (drop disallowed cells): held.
- D4 (`intake`, `intake-by-orch`) × D8 (timed intake): held.
- D6 (wiring re-read each tick) × D7 (timer cache across a level flip or restart): held.
- D6 × D8 (release offers under `orch`): broken, finding 1.
- D4 × D8 (agent's release under `orch`): broken, finding 2.
- D6 × D8 (refused triage start): broken, finding 3.
- D5 and PATTERN-run-relay × D6 and D7: broken, finding 4.
- D7 × D8 (tidy report and removal): broken, finding 5.
- D1 × D6 (worktree vs item level): unbounded, finding 6.
- D1 × PATTERN-autonomy-table (unread level): broken, finding 7.
- D2 (setting defaults, drift default `true`) × D10 (drop explicit false, notice on true keys): held.
- D2 (piecer verbs, knock-off) × the constraint on `stall-watch-fixes` and `piecer-hold-own-run`: held, since the constraint covers the landing order.
- D9 × D2: held.
- D11 (two-state toggle, comparison scan) × D1 and D10: held.
- D6 wiring × the constraint "no level comparison": held, since the wiring asks stopclass.
- D5 (`RELAY` sender) × D12 and D11 (role text): held. Open risks covers an orch started before the landing.

**Acceptance criteria and constraints**

- D6/D7/D8 module flow test: it covers triage, intake and tidy but no release offer, so the finding 1 conflict goes untested.
- D1/D4 unread-to-`halts` test: consistent with D1, but see finding 7.
- D3/D5 relay test: held.
- D2 arbiter test: held.
- D10 reinterpretation test: held.

Further tool calls: none.
