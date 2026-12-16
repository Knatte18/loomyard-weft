# Support log — autonomy-full-module

## Interview

The session ran autonomously, so no operator turn took place; each pick below is in the question ledger.

### Turn 1 — the board and the code

- Read the entry, the board and the four stall notes, `docs/research/stall-watch-holes.md`, the resolved table from the prime, and the PATTERN backgrounds for the autonomy table, the autonomy module and config layers.
- Five explore subagents mapped today's module, every `stopclass.Decide` site, the stall chain, the board path and the config carry-over.
- Findings that shaped the design:
  today's `internal/autonomyengine` is a relay plus answerer, hold and release offers, run in-process by the dobby;
  the triage, intake and tidy agents are started by the dobby, and their board writes are `lym board` children;
  earlier level renames shipped as reinterpretations in `internal/dobbyengine/reinterpret.go`;
  the three `setting:` rows only read their key at `off`.

### Turn 2 — parent mail

- The orch (creel #8767) said the stall study's causes are fixed by `step-loop-idle-stalled-unbounded`, `stall-watch-fixes` and `piecer-hold-own-run`,
  and that this run builds on those fixes and does not plan them; the note `stall-watch-holes-decisions` is folded into them.
  The record's scope and D9 follow it, and its Constraints name the landing-order overlap.

### Turn 3 — the design

- Settled every question the entry leaves to Discussion as auto-picks: `off` goes; the table keeps who-takes rows only; the module learns from the dobby's lines and its tick; hubs at `off` are carried by one reinterpretation.
- Checked tool facts: `lym creel post` has no program sender; `lym board intake start` exists and refuses off the prime's owner; no `lym board triage` verb exists.

### Lens review

Every lens returned a report. Duplicates are merged and named under each lens that raised them.

- bound-breaker BLOCKING, walkthrough 1: the dobby cannot conclude a triage agent the verb starts — fixed: D8's verb writes a triage record the dobby concludes from, as intake does.
- interactions 1, walkthrough 2, existing-paths 5: release offers ran under an `orch` cell D6 never acted on — fixed: D6 acts per verdict, offering on `release-draft`'s `orch`.
- interactions 2: the triage agent's release had no cell to read — fixed: D4 ties it to `release-draft` answering `orch`.
- interactions 3, bound-breaker: a refused triage start went to the orch — fixed: a refusal for work already under way drops the item (D6).
- interactions 4: the run relay's PATTERN text claimed every dobby line — fixed: the entry and D5 except the lines the module takes.
- interactions 5, walkthrough 4: Go cannot parse the tidy report and the removal guards were lost — fixed: D8 gives the report a removal list and the module re-checks each entry's guards.
- interactions 6, bound-breaker LOW: a `full` project under a `halts` worktree — fixed: D6 states the bound.
- interactions 7: the unread verdict in PATTERN-autonomy-table's background — fixed: D1 and a Review criterion.
- existing-paths 1: `stopclass.Settle` is a second level table — fixed: D2 drops its level parameter; Constraints pins its behaviour from the code.
- existing-paths 2: stored `off` stamps — fixed: D10 reads them as `halts`.
- existing-paths 3, bound-breaker: the config check refuses renamed values and the carries were unnamed — fixed: D10 makes `off` a renamed value and names the walk's carries for local layers and `run_settings`.
- existing-paths 4, bound-breaker LOW: relay state, creel fallback and the old mailbox across the upgrade — fixed: D5 takes them over; the program is named through `internal/agentname`.
- bound-breaker: an `operator` override on a `module` cell — fixed: D6's `operator` branch.
- bound-breaker: knock-off condition — fixed: D2 names the `SlackReach` check.
- board-scope 1: promote and release named as module verbs — fixed: D8's rationale states the narrowing and Open risks raises it for the parent.
- board-scope 2: the module's stall choice — kept in Open risks for the parent (class decision); D9 unchanged.
- board-scope 3: the combined result with `stall-watch-fixes` at `halts` — fixed: stated in Constraints.
- board-scope 4: "relay" clashes with the Slack relay — fixed: the term is "run relay".
- walkthrough 3: release offers poll the board — fixed: D7 bounds the read to once a minute while the module runs.
- walkthrough 5: cells on folded rows widen what lym does — fixed: D10 folds them into `note-to-task`, the strictest winning.
- walkthrough 6: a held round at the hard cap — fixed: D3 sends it to the parent.
- walkthrough 7: `judge_ask_parent: false` in `run_settings` — fixed: D10 drops it there too.
- walkthrough 8: fallback sender, the dobby's intake step, the triage conclusion line — fixed: D6 mails as the module, D7 removes the dobby's intake step and lists the conclusion line.
- leanness: Auto-mode assumptions repeat the Decisions — fixed: one pointer line each.
- leanness: D9 repeats D2 — fixed: shortened to the module's part.
- leanness: D3's package list and the second plan note — fixed: moved to and trimmed in Notes for the plan writer.
- leanness: Open risks that need no parent call — fixed: the sender risk became D11's same-change rule, the `halts` behaviour risk was dropped as an operator decision.
- leanness: D4's rationale restates the Goal — fixed: trimmed.
- leanness: D2 and Constraints both state the defaults — fixed: D2 points at Constraints.
- leanness: Turn 1 restates exploration — rejected: the lens itself asks for no action.

## Rejected alternatives

- **Keep `off` as a level.** Once run machinery is core and the orch settles every stop, `off` equals `halts`; keeping it keeps a column that says nothing.
- **Drop `halts` and keep `off` as the base.** The base level is the one where the orch settles stops, which is `halts`' meaning in the glossary; renaming adds churn on every hub and in the status bar.
- **Keep the run-stop rows in the table with `orch` at both levels.** Rows whose cells never differ say nothing per level, and the entry asks for one rule.
- **Keep `budget-accept` off at `full`.** The arbiter's accept of a round whose open BLOCKING findings are all deferred is run machinery, so core runs it beside the hand-on of every other escalated round; the Bouncer accepts a clean round itself.
- **Keep the module in charge of the answerer and the relay.** The answerer is run machinery the operator made core, so the relay must run at every level and cannot sit in a module wired only at `full`.
- **Let the module read its input from a creel mailbox through a verb.** No verb reads a program's mailbox, and the dobby already decides when each line is due; an in-process hand keeps one copy of those rules.
- **Give `lym creel post` a flag to sign as a program.** Any caller could then sign as a lym program, which breaks creel's sender trust.
- **Let the module release every releasable draft itself.** Release needs a judgement of dependencies and holds that Go cannot make; the triage agent releases its own tasks and the orch judges the rest.
- **Move the board-tidy agent into the module.** At `halts` its report still helps the orch, and the prime's upkeep checks run in it; only its removals are the module's.
- **Let the module choose between piecer and orch for a standing stall.** The operator made the piecer core at every level, which leaves nothing to choose.
- **File the user note for an operator-only step at `full` only.** Run machinery takes no level branch (D2), and a level compare outside `stopclass` breaks PATTERN-autonomy-table; at `halts` the note reaches an operator who is present.

## Review rounds

- Round 1: the review raised 31 findings; the fixer fixed every one but F25, a decision for the parent on promote and release.
  The parent answered F25 with the added entry `F25: D8 stands; the module promotes and releases through the triage agent`.
- Round 3: F13 was disputed, since the arbiter's prompt hands on a deferred round whose accept is closed before its continue rule.
  F14 carried the added entry `Operator-only steps at full reach the operator, never only the orch` into D3, with the facts below.

### Facts read for the operator-only step (round 3)

- Detection: a launch tenter refuses fails with an error matching `tenting.ErrRefused` (`internal/tenting/tenting.go`),
  whose way forward names `lym tenter approve` (`internal/shuttleengine/tenter.go`, `internal/shuttleengine/doc.go`).
  A socket probe that fails inside tenter matches `ErrRefused` too and names no approval.
  `classOf` in `internal/sheddriver/stopidentity.go` gives `operator-step` only to an awaiting stop that awaits the operator,
  so the driver detects no run waiting on an approval today;
  the orch may class such a stop itself and relay its knock-off (`ClassOperatorStep` in `internal/stopclass/stopclass.go`).
  Unverified: how the failed launch surfaces as a stop of the run, which the plan must read before it adds the `classOf` case.
- Hold: `lym tender pause <slug> --hold <reason>` keeps the reason on the run's pause record entry, and only a resume naming the slug lifts it
  (`lym tender pause --help`, `internal/pauserecord/record.go`); today's module holds through the same seam (`internal/autonomyengine/module.go`).
- User note: the board's built-in `user` type label, handle letter U, marks a note naming a step only the operator can take,
  and closing it done ends every wait on it (`internal/boardengine/userstep.go`, `internal/boardengine/dependency.go`).
  `lym board upsert` files it.
- Stall chain: with the run's pause record covering it, the knock-off watch reads no stall and chases none
  (`pause.Covered` in `internal/dobbyengine/knockoff.go`); the run notices read the cover too (`internal/dobbyengine/runnotice.go`).
  Unverified: that the run watch's stop line for a paused run reaches no piecer, which the D3 criterion's test pins.
- Slack: a knock-off post opens with `slackengine.KnockOffPrefix`, lym's and an orch's alike (`internal/slackengine/knockoffmention.go`).
  Unverified: that the halt's knock-off body carries the way forward's commands, and the verb an orch posts its knock-off through.

## Question ledger

- Q1 (resolved, auto-pick): does `off` stay? No; D1. Reason: equal to `halts` once the orch settles every stop.
- Q2 (resolved, auto-pick): which rows remain? The who-takes rows of D4, with `note-to-task` new; every run mechanism and run stop goes (D2, D3).
- Q3 (resolved, auto-pick): how does the module learn when to act? The dobby's lines in-process and a probe-tick call for timers (D7).
- Q4 (resolved, auto-pick): how are hubs at `off` or `halts` carried? One reinterpretation, `off` read as `halts` everywhere (D10).
- Q5 (resolved, auto-pick): what does core do with a round past its budget? The Bouncer accepts a clean round; the arbiter accepts one whose open BLOCKING findings are all deferred and hands every other to the parent once the budget rules leave it no continue (D2).
- Q6 (resolved, auto-pick): how do the three `setting:` rows behave at every level? Their keys decide; `drift.judge_ask_parent` defaults to `true` (D2).
- Q7 (resolved, auto-pick): where does today's module code go? The relay core keeps its relay parts; the module keeps release offers and takes the board path (D5, D6).
- Q8 (resolved, auto-pick): how does the module mail the orch with no program-sender verb? An in-process creel client scoped to its program (D6).
- Q9 (resolved, parent mail #8767): the stall study's causes are other tasks' work.
- Q10 (resolved, by the entry): the entry's Idea gives the module the choice after a standing stall, but its `Decided by the operator` section makes the piecer core at every level, which D9 follows.
- Q11 (resolved, by the parent's added entry on F25): the entry names promote and release as module verbs; D8 leaves them with the triage agent and the orch.
- Q12 (resolved, auto-pick): what is the core relay called? "Run relay", since "relay" alone names the Slack relay (D12).
- Q13 (resolved, auto-pick): which part carries the operator-only step? The run relay, at every level: the driver classes the halt, the run relay holds the run and files the user note, the knock-off is the Slack post (D3).
