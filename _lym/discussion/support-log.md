# Support log — full-autonomy-dobby-check

## Interview

This session ran autonomously, so no operator answered; each turn below is a question the design raised and the pick made, recorded in the Question ledger as an auto-pick.

### Turn 1 — exploration

Five research subagents read: the dobby loop and the stall chase of `eba83180a`;
the arbiter call and issue #319;
`lym board intake` and the orch's intake and autonomy role files;
run states, idleness, gate budgets and timing data;
and the `self-healing-autonomy` project's record and landed entries.
Findings that shaped the design:
the chase landed at 12:11 on 2026-11-30, after the incident;
the arbiter call writes `attempt.json` before rendering its prompt;
the hub's logs show no spawn line for either failed attempt, and a hand-back within a second of each `spawned_at`;
`bc7ba275d` changed the arbiter stencil two minutes before the stencil drift lines;
the timing report has phase medians, no row medians;
darn's default profile is `light`;
`lym board merge` folds entries.

### Turn 2 — where the check lives and at which levels

Recommended: the new stall kinds join the existing chase and its ladder, under `true` and `full`; intake and triage only under `full`, only in the prime's dobby.
Alternatives: a separate full-only check (duplicates the chase's state and pause handling); everything under `full` only (leaves `true` runs with the same silent stalls).
Pick: recommended (auto-pick).

### Turn 3 — the arbiter fix

Recommended: render before recording the attempt, and hand a newer-stencil refusal over to the on-disk build; keep every other error a hand-back the chase covers.
Alternatives: a dobby-side detector only (the run still halts and a spawn is still spent); retrying the spawn in the same stale driver (the refusal repeats).
Pick: recommended (auto-pick).

### Turn 4 — the stall bounds

Recommended: arbiter-missing at 3 minutes and chased at once; the halt, idle and gate kinds after `beam.halt_chase_min`; row overrun at three times the phase median, floored at 60 minutes, 180 minutes with thin history.
Alternatives: config keys for every bound (YAGNI until a bound proves wrong); a fixed row bound (the entry asks for the row's usual time).
Pick: recommended (auto-pick).

### Turn 5 — intake

Recommended: one intake agent package and verb that the dobby under `full` and the orch on the operator's ask both use, with the fork's rules moved into its stencil, and the task guard extended to its strand.
Alternatives: keep the orch fork and give the dobby a copy of the rules (two copies drift); have the dobby mail the orch to run intake (the operator ruled the orch never runs intake under `full`).
Pick: recommended (auto-pick).

### Turn 6 — triage and what autonomy starts on its own

Recommended: the dobby mails new bug notes once; the orch under `full` promotes, bundles and chains them as darn light, and leaves anything larger, a Sketch or a feature as a note for the operator.
Alternatives: the dobby promotes and starts tasks itself (needs model judgement on scope, which the dobby lacks); triage all existing bug notes at first run (sweeps up notes the operator may have parked).
Pick: recommended (auto-pick).

### Turn 7 — lens review

Six forks reviewed the record, one per lens; every fork returned a report.
Duplicates across lenses are merged into one line.

- bound-breaker, interactions, walkthrough: D4 chased an arbiter still inside its startup while the driver held its lock — fixed: D4 needs the driver lock released and leaves a held attempt to the driver's deadline.
- existing-paths: D4 chased an attempt left at an earlier stop key forever — fixed: only an attempt at the current stop key counts.
- interactions, walkthrough, bound-breaker: one stall raised several chases and severe posts across kinds, and D4 with the `settle: orch` chase — fixed: D9's one-chase-per-key precedence, covering the existing kinds too.
- walkthrough, bound-breaker: D5 took in `settle: operator` halts — fixed: D5 takes only halts with no stamp.
- interactions: "arbiter in flight" undefined between D4 and D5 — fixed: D5 names an attempt at the current key with a live strand.
- interactions, existing-paths: D3's hand-over kept the escalation class — fixed: D3 retracks the stop as stale-build before recording the hand-over.
- bound-breaker: D3's rationale misstated why a stale driver never handed over — fixed: the rule table settles the escalation through the arbiter first.
- bound-breaker: the tackler hits the same refusal — fixed: D3 covers the tackler's judge call too.
- existing-paths, bound-breaker: D7 named the build timeout and duplicated the gate-hold notice — fixed: D7 promotes the gate-hold notice's condition and bound, and adds verify markers.
- bound-breaker: D8 had no declared-wait exemption — fixed: D8 exempts D5's declared waits.
- bound-breaker: D8's "active" wording, the field that counts as a change and the medians lost on re-exec — fixed: sleep-removed medians, row and history length as the change, medians kept in the state record.
- walkthrough: D6 and D8 named no orch action and paged the operator for slowness — fixed: D9 names an action per kind, D6 and D8 never go severe, and the role's Chases section names each kind.
- board-scope, existing-paths: D6 did not exempt a park, and the quiet window's off switch — fixed: D6 takes D5's declared waits and inherits the notice's quiet window.
- interactions, walkthrough, bound-breaker: the intake agent's liveness, conclusion and report had no record across processes, and none reached the orch under `true` — fixed: D10's intake record and lock, and D12 concluding at every level.
- bound-breaker: issue text by an outsider could start work with no operator step — fixed: D13 lists notes from another author's issue as left for the operator, and `hubissues` gains the author.
- walkthrough, existing-paths, bound-breaker: the triage watermark had no home and was lost on an owner change — fixed: it lives in the dobby state record, and a missing one restarts at the dobby's start, leaving older notes to the operator.
- walkthrough: D14 left the order of promote, profile and release open — fixed: recipe, profile and `depends_on` are set before the release.
- bound-breaker: D15 left releases open — fixed: the guard also refuses a release, keyed on the role.
- board-scope: the glossary's task line contradicted D14 — fixed: D16 changes it.
- board-scope: D9's recipient wording — fixed: D9 says the nearest live orch is the run's parent orch.
- existing-paths: D11's key layering — fixed: the key is hub-wide, read from the prime.
- board-scope: D10 also moves the orch's operator-asked intake — rejected: one source of the intake rules is the point of D10, and the entry does not rule it out.
- bound-breaker: D6 and the question stall both fire for one creel question — fixed by D9's precedence.
- bound-breaker: the one-agent bound raced — fixed: D10's lock around check and spawn.
- leanness: the `p0-is-the-hub-beam-value` and `dobby-parked-runs` risks — fixed: the first cut as a text-only overlap, the second moved into D5's declared waits.
- leanness: Auto-mode assumptions, PATTERN restatements, the chase's landing time, the Goal's mechanism and the Scope duplicate of D14 — fixed: each trimmed or cut.

## Rejected alternatives

- A separate full-only dobby loop for stalls: duplicates the chase's dedup state, pause handling and severe ladder, and `PATTERN-daemon-wakeups` asks for no new loop.
- Detecting #319 only from the dobby: the run still halts, a spawn is still spent, and the stale driver would fail the same way on the next attempt.
- A 3-minute bound for an arbiter with no strand: a healthy start can take longer behind a failed skill-load turn, so the driver lock decides instead.
- Config keys for the row-overrun bounds: no one has asked to tune them, and named constants are easy to promote later.
- A fixed row-overrun bound: the entry asks for the row's usual time, which the landed archive already gives per phase.
- Keeping the orch's intake fork beside a dobby intake agent: two copies of the intake rules.
- The dobby starting bug tasks itself: deciding whether a bug fits one darn light run needs judgement, which is the orch's.
- Triaging every bug note on the board at first run: older notes may be ones the operator chose to hold.
- Starting darn solid or wide, raddle splits or features from triage: the operator named large starts as the risky step.

## Review rounds

### Round 1

The review raised 24 findings, 3 of them blocking; every premise held against the code, and every finding was fixed.

- D5 now tells the driver park marker every hand-back writes from a recipe's planned park, and exempts halts tracked under the empty class, `Beam-Await` and the raddle split approval.
- D9's precedence splits severe kinds from slow ones, keeps the chased keys in the state record, and runs the new kinds' intervals on awake time.
- D13 checks comment authors, reads each note's beam autonomy, counts a note new at its first sighting, and marks it mailed only on a successful send.
  The token login was observed with `gh api user` on 2026-11-30.
- D4 gained the start grace and a live-arbiter check, and lost its attempt-number key.
- D7, D8, D10, D11, D12 and D15 gained the bounds, ways forward and acceptance rows the review asked for.

### Round 2

The review raised 6 findings, 4 of them blocking; every premise held against the code, and every finding was fixed.

- D5 lost its wait-by-design exemption: the Bouncer escalation is the only producer that returns Awaiting, so an unstamped awaiting halt is an escalation the orch must rule on.
  Each declared wait now counts only in the run state it waits in, so none holds a halt off.
- D9's severe cover lasts only while the covering stall stands, and the chased keys follow the stalls through a pause and a level that reads off.
- D15 bounds `lym board intake import` from the intake strand, D13 lists a mailed note again when its `issues` grow, and D14 promotes only a note whose `issues` match its latest triage line.
- D13 replaced its watermark with a seen set that a first pass seeds without mailing.
- D7 chases a gate or verify stall on the tick it opens, and D4's grace states its real purpose.

## Question ledger

- Resolved (auto-pick): new stall kinds run under `true` and `full`; intake and triage under `full` only. Rationale in D1.
- Resolved (auto-pick): the #319 fix is render-before-record plus a hand-over on a newer stencil board copy. Rationale in D2 and D3.
- Resolved (auto-pick): an arbiter stall needs the driver lock released and no live arbiter strand, waits out the driver start grace, and is then chased at once; the 3-minute bound of the first draft was dropped in the lens review. Rationale in D4.
- Resolved (auto-pick): row-overrun bound from phase medians, factor 3, floor 60 minutes, fallback 180 minutes, refreshed every 6 hours. Rationale in D8.
- Resolved (auto-pick): one intake agent for the dobby and the orch, with its own verb and stencil. Rationale in D10.
- Resolved (auto-pick): `beam.intake_interval_min` defaults to 30, floored at 5. Rationale in D11.
- Resolved (auto-pick): triage takes only bug notes absent from its seen set, which a first pass seeds with every bug note then on the board, under a beam at `full`. Rationale in D13.
- Resolved (auto-pick): the orch starts only darn light tasks from triaged bug notes, and never Sketches, features or larger profiles. Rationale in D14.
- Resolved (auto-pick): idle and row-overrun stalls are chased but never posted as severe. Rationale in D9.
- Resolved (auto-pick): notes whose issue, or a comment on it, another author wrote are left for the operator. Rationale in D13.
- Open, unresolvable by research: the exact text of the render error behind #319, which no kept record holds; D2 and D3 hold either way.
