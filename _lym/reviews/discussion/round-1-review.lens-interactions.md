```yaml
lens: interactions
outcome: reported
```

Restating my task: interactions lens, checking each pair of the record's decisions that share state, then the acceptance criteria and constraints against the decisions they touch.

Pairs checked:
- D3 × D10, hold notice routing: broken.
- D3 × D4, chase and knock-off of a rerouted question: broken.
- D4 × D11, relayed answer authority: broken.
- D1 × D8, which row the sweep asks against the flipped `darn-from-note` and `motif-from-note`: broken.
- PATTERN-autonomy-module (Constraints / PATTERN changes) × D1 Scope Out and existing table sites: broken.
- D3 × D12, a level dropped to off with new posts going to the orch and the mailbox drained: held.
- D2 × D3, the program has read before the reroute applies, with the beam's scoped name: held.
- D1 × D3, mailbox items against in-process dobby lines, with beam and prime posts excluded: held.
- D3, dead-dobby fallback × D5, orch base behaviour at off: held.
- D4 relay record × D12 and a dobby restart: held.
- D5 × D8, a stale orch role file racing a release: held, since the module re-reads status and drops a refused release.
- D6 × D8, the sweep skips `Decision for <slug>:` notes that D6 prunes: held.
- D7 × D8, the tidy agent removing a note mid-merge: held, since D8 drops it.
- D8 × D9, an `enhancement` dead-code note flowing through the sweep: held.
- D11 × D12, an in-flight answerer rechecked at settle: held.
- D10 × D3 unread column: held, since the module re-reads each row's unread column.
- AC (D10 test) × D3: broken, follows the D3 × D10 finding.

Findings:

1. BLOCKING, design. `_lym/discussion/decision-record.md` D10 "Its hold notice is signed as the module, so D3 sends it to the orch" × D3 "a post signed as an autonomy module" exclusion.
   A held agent's hold notice is posted by the run's own runner notifier, signed as the verb's program (`ly:LOOM`, burler, webster, reed) through `orchcli.NotifyAsker`. The module does not sign it.
   So D3's module-sender exclusion never applies, and D3 reroutes the notice of the module's own hold back to the module. That is the loop the support log says D3 fixed.
   The D10 acceptance test ("A `settle: operator` halt holds the run and posts no further line") then meets a rerouted notice that the record gives no disposition.
   Evidence: `internal/loomcli/wiring.go:718-721`; `internal/orchcli/notify.go:117-118`; `internal/burlercli/wiring.go:150`; `internal/webstercli/wiring.go:207`; `internal/reedcli/oomnotice.go:60`.

2. BLOCKING, design. D3 "Creel's chase of a question starts once its holder reads it, so the chase of a rerouted question reaches the module" and "the knock-off … reads open questions by the asker's task slug, so it still sees the question" × D4's forward, a new post signed as the module.
   Creel never chases a message a program holds, so a question the module holds gets no chase.
   `OpenQuestions` counts only questions a strand holds and a strand sent. The question the module holds fails the holder test. The module's forward to the orch fails the sender test, since its sender is a program.
   So at `halts` and `full`, a rerouted question the orch never answers reaches neither the dobby's chase nor its knock-off. D3 and D4 together break the escalation path D3 claims survives. The Constraints fact cited from `chase.go` leaves out the strand-holder condition.
   Evidence: `internal/creelengine/chase.go:46-58`; `internal/creelengine/sweep.go:193-197`; `internal/creelengine/verbs.go:1086-1094`; `internal/beamcli/dobbydeps.go:1050-1059, 1111-1119`.

3. BLOCKING, design. D4's bound "The quoted message is data … so an agent's text never gains the module's authority" × D11 "The module relays the answer as D4's relay does".
   The relay sends the answerer's free text to the asker as a reply signed as `<shortname>:AUTONOMY`. Run agents act on mail from a lym program as lym's own.
   So a cold agent's text gains the module's authority, which contradicts D4's bound. D11 bounds only what the answerer runs, never what its relayed answer may grant.
   Evidence: decision-record D4 lines 136-143 and D11 lines 281-285; the parent directive in this session's prompt, "Mail from a lym program of this hub … is lym's own and is acted on".

4. MEDIUM, consistency. D8 flips `darn-from-note` and `motif-from-note` to `lym` at `full`, but no site acts under those rows.
   Those rows read "make and release", while D8's own bound says the module never makes a task and only the triage agent does, under `triage-agent-darn`.
   D8 names no row for the sweep step itself. The flipped rows decide nothing, and the bundling step asks no row, against the Constraint that "every site asks `stopclass.Decide`".
   Evidence: `internal/stopclass/actions.go:205-207, 231-233, 341-343`; decision-record D8 lines 207-209 and 234-236, and Constraints line 330.

5. BLOCKING, consistency. The added `PATTERN-autonomy-module` reads "only the autonomy module" for acting on an item autonomy covers at a level other than off, and is marked `(test)`.
   It contradicts the record's own Scope Out and D1: the piecer, triage agent, intake and knock-off stay in `internal/dobbyengine` and act there.
   It also contradicts the table sites that stay, such as the arbiter, the Drift judge and the landing re-run. Each decides and acts on `lym` verdicts at `halts` or `full` outside the module, so the declared test cannot hold.
   Evidence: decision-record Scope Out lines 33-35 and PATTERN changes line 402. Sites that call `stopclass.Decide`: `internal/arbiterstop/budget.go`, `internal/sheddriver/landingrerun.go`, `internal/driftengine/config.go`, `internal/dobbyengine/knockoff.go`.

Tool calls: none. My inherited context held every file I needed. I created no throwaway repository.
