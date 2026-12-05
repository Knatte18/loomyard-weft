# Support log — full-autonomy-real-rules

## Interview

Autonomous run: no operator interview. The parent sent one direction.

### Turn 1 — parent direction (creel #5823, `ly:orch`, 2026-12-05)

Full autonomy is driven by a watcher inside lym: lym watches the runs and sends one creel mail to the orch when something notable happens.
Waking the orch is expensive, so the watcher settles or batches small events itself and wakes the orch only for events that need judgement.
The entry's six rules are inputs, not the design.
Taken as the frame of the Goal and of D1.

### Turn 2 — evidence from the archived records

- Arbiter verdicts (`archive/<slug>/*:_lym/shed/<slug>/arbiter/attempt-N/verdict.yaml` in Bolt) for `area-abi9-proof`,
  `finalize-tiers-off-farm` and `fabric-slug-and-broad-tests` (two attempts): every one `hand-on`, cause `decision`,
  no BLOCKING finding, green gate, each with a recommendation the orch took within seconds.
  The stated reason in each: scope closed, `decision add` refuses, `--in-scope` fits only a finding the record asks for.
- `farm-dotnet-warm-tree` tackler verdict: `hand-back`, a scope choice between measuring on the farm and closing as no-build;
  the orch chose no-build.
- `landing-lock-rerun-waste` drive report: landing stop, the only failure `internal/loomcli` over its time budget, no rerun;
  orch resumed 34 s later and the run landed.
- Event record: the orch moved `landlock-trial-binaries` out of `closed-area` and released it after asking the operator.

### Turn 3 — parent direction (creel #5825, `ly:orch`, 2026-12-05)

(1) When and how often the orch is woken is config, not code: which event classes wake it, which are batched, and the interval.
(2) Cold one-shot agents may be cheaper than waking the orch: weigh which calls go to such agents, with a fitted model,
such as Sonnet triaging bug notes into tasks, and which need the orch's context.
Taken into D1 (event classes, `beam.orch_wake_batched`, `beam.report_batch_min`, the `orch-wake` row's `setting` cell)
and D9 (the seating table and the triage agent).
The first draft's `landing-report` row was replaced by the `orch-wake` row.

### Turn 4 — lens review

Every lens returned a report. Duplicates are merged and named by every lens that raised them.

- existing-paths 1, bound-breaker 1, walkthrough 1, interactions 3 — D4's continue is refused at the hard cap: fixed; the grant raises the segment's effective cap, read by every cap reader.
- interactions 1, walkthrough 2, bound-breaker 7 — a batched hand-back or chase goes severe before the flush: fixed; `hand-back` and `chase` are not batchable, and the keys sit under `set-triage-keys`.
- interactions 2 — a list-valued `setting` cell gives no single verdict: fixed; D1 says the site holding `setting` reads the list for its class.
- interactions 3, walkthrough 6 — no closing verb for a fixer-work ruling at the hard cap: fixed; D3 accepts at the cap and names the work in the note.
- interactions 4, bound-breaker 5 — the triage fallback has no orch seat: fixed; `darn-from-triage` stays `orch`, and a new `triage-agent` row seats the agent.
- interactions 5 — run notices record no hub event today: fixed; D1 says every class records one.
- interactions 6 — the triage line has no class: fixed; Scope says triage keeps its own path.
- interactions 7 — the triage agent could turn a decision note into a task: fixed; it skips `Decision for` notes, and D3 puts the orch's action in the decision note.
- interactions 8, leanness (outside lens) — run_settings for per-worktree flush keys: fixed; set in `beam.yaml` only.
- interactions 9, bound-breaker 4 — note slugs collide across rounds: fixed; the slug adds perch and round.
- existing-paths 2, walkthrough 4, bound-breaker 2 — D5 has no structured cause and no caller ahead of the class bound: fixed; a typed landing-halt kind, and the hand-back rule asks the row first.
- bound-breaker 3 — D5's once-per-visit bound is lost on restart: fixed; the re-run is recorded in the run's records.
- existing-paths 3 — landing notice key and owed line: fixed; `beam.land_notice` decides owed, batching clears the owed line, the motif Sketch line always wakes.
- existing-paths 4, bound-breaker 8 — the board admission claim was backwards: fixed; D9 names a new guard keyed on the triage record.
- existing-paths 5 — a dobby restart could start a second triage agent: fixed; record stands for the agent's life, tick recorded at its end or the fallback.
- walkthrough 3 — the flush cannot scope events to its worktree: fixed; by the event's slug against the board's parent beam.
- walkthrough 5 — mixed-level triage batches: fixed; the agent takes only notes whose level the `triage-agent` row answers `lym`.
- bound-breaker 6 — a time-only mark skips a late-committed event: fixed; an overlapping read window deduped by id.
- existing-paths 6, 7 — arbiter notes pass the board guard; third-halt class still fires: no change needed, confirmed.
- board-scope 1 (class `decision`) — frame and D9 rest only on creel mail: kept, and raised as a question for the parent under Open risks.
- board-scope 2 — departures from rules 3 and 4 not under Open risks: fixed; added there.
- leanness — Goal evidence list: fixed; moved to Turn 2, keeping the `parentlock` fact in D5's rationale.
- leanness — Notes for the plan writer repeat relevant.md: fixed; cut to the two model hints.
- leanness — Scope In mirrors the decisions: fixed; one pointer line.
- leanness — Constraints restate decisions: fixed; the PATTERN-lym-files, PATTERN-landing and PATTERN-run-records bullets are cut.
- leanness — Auto-mode assumptions restate values: fixed; each names its decision.
- leanness — D3 forward reference to D9: fixed; cut.
- leanness — D9's two orch rows: rejected; they bound what the triage agent and the arbiter may take.
- leanness (outside lens) — triage outcomes reach the orch only at the flush: rejected as a finding; it is D1's stated default for `lym-settle`.

## Rejected alternatives

- Fresh-agent retry of an unnamed writer block (entry rule 3): the tackler already takes the stop, and the one case was a scope choice.
- Retry a landing when the parent lock frees (entry rule 4 as worded): a busy lock is no halt; the halt seen was a budget-only failure.
- Host the watcher in `orchengine.Watcher`: it watches the orch session's context, not runs; the dobby already sends run mail.
- A separate outbox store for batched lines: the event record already holds each settle with its why.
- Batch every dobby line (chases, run notices, triage): those already fire once per episode or on a cadence, and most need judgement.
- Let the arbiter accept over an open BLOCKING finding at `full`: `accept-held` is `held` at `full`, an operator-only row the entry keeps.
- Raise the hard cap more than once: one round bounds the cost; a second cap is a severe halt.
- A fixed set of batched events in code: the parent asked for config.
- A per-class map key (class to `wake` or `batch`): one list of batched classes says the same with one value per class fewer.
- Cold agents for hand-backs the arbiter and tackler could not settle: those need cross-run context or the operator.
- A triage agent at `halts` too: at `halts` the operator still makes tasks from notes, so the row stays `orch` there.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 — Where does the watcher live? Auto-pick: the dobby, since it ticks per worktree and already mails the orch about runs.
- Q2 — How is a batched report sent? Auto-pick: one mail per `beam.report_batch_min`, read from the event record, none when empty.
- Q3 — Defaults? Auto-pick: `beam.report_batch_min` 60 minutes; `beam.orch_wake_batched` lists `landing` and `lym-settle`.
- Q4 — How is wake-or-batch configured? Auto-pick: the `orch-wake` row is `setting` at `full`, naming `beam.orch_wake_batched`;
  `orch` at `off` and `halts`, so those levels keep today's delivery.
- Q9 — Which orch calls go to cold agents? Auto-pick: review rulings (arbiter), unnamed stops (tackler), and note triage (new triage agent);
  the rest stay with the orch.
- Q10 — Triage agent model? Auto-pick: `beam.triage_agent_model`, default `sonnet[medium]`, the intake agent's spec.
- Q5 — How does the arbiter record a closed-scope ruling? Auto-pick: a `Decision for <slug>:` board note, the channel `lym loom decision add`'s refusal names.
- Q6 — Which landing halts get a re-run? Auto-pick: budget-only failures and a memory-pressure stop, once per Finalize visit.
- Q7 — Rule 3 as written? Auto-pick: dropped for a recommended option in the tackler's question.
- Q8 — Where is slow settling measured? Auto-pick: convergence from run records per stop class; digest counts wakes from hub events.
