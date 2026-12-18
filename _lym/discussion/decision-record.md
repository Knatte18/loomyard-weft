## Goal

lym board triage start and lym board release-offers, with the triage record the dobby concludes from

Takes: autonomy-two-levels landed: note-to-task, release-draft and the verdict module are in the table. Code facts: the start of the triage agent is in internal/dobbyengine/triageagent.go, its record and strand guard in internal/boardengine/triageguard.go, and internal/boardcli/intakestart.go with internal/intakeagent and battencli.IntakeShuttle is the shape to follow; the import allowlist of internal/dobbyengine (seam_enforcement_test.go) needs a line for internal/triageagent. The raddle store's drafts and the offer planning are in internal/autonomyengine/release.go.
Delivers: D8's triage bullet: internal/triageagent (new) holds the agent's prompt, spec and start, taken out of internal/dobbyengine; lym board triage start (new) with its payload, record, refusals and left-out notes; the dobby concludes the agent from that record, with the deadline, the owed and mailed hand-on marks, the ended mark checkTriageStrand reads, the older build's records, and no triage agent entry of its own. Until autonomy-board-module lands, the dobby's own triage step runs the verb as a child where note-to-task answers module, and the hand-on goes out by the path it takes today; the module's hand-over of a line and of a hand-on is that part's. D8's release bullet: lym board release-offers (new), and the offer compared by revised. Today's offer step in internal/autonomyengine reads the verb as a child, and converts each fingerprint its record holds to the revised values of its first read, so no standing draft is offered again. The intake and tidy bullets are autonomy-board-module's.
Exports: lym board triage start, run as a child by the triage step of internal/dobbyengine in this part; lym board release-offers, run as a child by the offer step of internal/autonomyengine in this part; internal/triageagent's start, called by internal/boardcli in this part, and its record reading, called by internal/dobbyengine in this part.

## Scope

The part changes these packages:

- internal/triageagent (about 420 changed lines)
- internal/boardcli (about 570 changed lines)
- internal/boardengine (about 250 changed lines)
- internal/dobbyengine (about 400 changed lines)
- internal/battencli (about 70 changed lines)
- internal/autonomyengine (about 120 changed lines)
- internal/beamcli (about 70 changed lines)
- internal/hubgeom (about 10 changed lines)
- docs (about 20 changed lines)
- pattern (about 5 changed lines)

## Decisions

### D8 — The board path the module carries

- Triage: for a triage or sweep line, the module runs `lym board triage start` (new) with the line's notes.
  The verb starts the triage agent the dobby starts today.
  The prompt's writes and the record's release flag are read at each listed note's own level and cell overrides,
  the release as D4 states.
  The verb's payload carries the notes with their new and due marks, the sweep flag and the line's level.
  It writes a triage record, as `lym board intake start` writes the intake record, which carries those,
  the strand's GUID and name, the start time, the deadline, the attempt directory, the release flag, each note's waits,
  the owed hand-on once the agent ended, the mark that the hand-on was mailed and the mark that the record ended.
  It refuses while any triage record stands unconcluded, not only while its strand is live, so an owed hand-on is never overwritten,
  and on any machine but the worktree's owner machine.
  Only a refusal over a record whose strand is live drops the line (D6);
  one over a record whose strand has ended is a failed verb, and its line goes to the orch with the refusal quoted.
  The record has an end:
  - Past its deadline, moved out by usage-limit waits as today, the dobby ends the agent, owes the line's hand-on and has it mailed once:
    by the module's hand-over while the module runs, by the run relay while it does not.
    Once the hand-over answers mailed to the orch, or the run relay's mail is out,
    the notes enter the triage memory and the record is removed, so the next line starts an agent.
  - A conclusion step that fails is tried again on later ticks and logged once per episode.
    A hand-on already mailed is marked on the record, so no retry or restart mails it twice.
    A report that does not read waits for the deadline, since it may be caught mid-write.
  - An agent an older build left in the state record's triage-agent entry is concluded from that entry alone,
    and the bare record beside it goes with it.
    A record with no such entry that does not decode, or lacks the deadline or the attempt directory, is removed with no mail;
    a crash of an older build can leave one, and its notes were never marked and stay fresh.
    Today `startTriageAgent` in `internal/dobbyengine/triageagent.go` removes such a record at the next start.
  - The dobby marks the record ended before it stops the strand,
    and `checkTriageStrand` in `internal/boardengine/triageguard.go` refuses the strand's writes from then on.
    Today `endTriageAgent` removes the record for the same end, so a strand whose stop failed can write nothing.

  Its bound:
  it refuses a run agent's session, as `boardengine.IsRunAgentSession` judges it;
  it refuses where the worktree's own level does not run the module,
  so an orch at `halts` cannot start the agent over the notes of a project at `full`,
  and its way forward is to put the notes to the operator, as D7's run relay instruction says;
  and it reads each listed note again and leaves out each one whose `note-to-task` cell, at the note's own level and cell overrides,
  answers no `module`, or that is no open note under the worktree's beam, is a Sketch, is parked,
  carries outsider text or `triage_skip`, is a feature note the operator keeps, or is titled `Decision for <slug>:`.
  It names the notes it left out in its output, writes only the others into the triage record and starts the agent over them.
  It refuses only when no note is left, as under a worktree at `full` where every listed note's own cell fails, such as a project at `halts`;
  that refusal's way forward is for the operator to take the notes to tasks by hand,
  and for an orch to put them to the operator through the channel D6 names for the notes' level.
  A module line with no note left is dropped and not mailed to the orch, since the next board read no longer covers those notes.
  Within that bound, a caller can start the agent over notes the dobby's own line would have left out, such as notes a live run already covers;
  the agent's prompt and the board's refusals bound what it writes from them.
  The dobby concludes the agent from that record, moves the line's notes into its triage memory and keeps them off later lines while the agent lives,
  and keeps no triage agent entry of its own.
  At `halts` the line goes to the orch with the instruction the `note-to-task` cell gives, which is to put it to the operator.
- Release: the triage agent releases the tasks it makes (D4).
  The module offers the orch every other releasable draft, as today's module does, and the orch releases or leaves it.
  The module learns the drafts from `lym board release-offers` (new), a read-only verb that writes nothing.
  It prints each draft today's `planOffers` and `offerDrafts` in `internal/autonomyengine/release.go` would offer:
  from the drafts the raddle store lists as filed, the type and module labels, the project bundled fixes go to and the wait graph.
  An offer compares `revised`, which stands in for today's digest as the change that offers a draft again:
  the `revised` of the draft, and for a project's offer the `revised` of the project and of each draft member,
  since `offerFingerprint` in `internal/autonomyengine/release.go` digests all of them.
  `lym board release-offers` prints each of those.
- Intake: once each `beam.intake_interval_min`, the prime's module runs `lym board intake start`,
  and mails the orch the intake conclusion's line.
  The dobby's memory of failed issues and of waiting issues already named moves to the module's cache.
  The verb takes a list of issues to leave out.
  The module passes it each issue an earlier agent reported failed, and each waiting issue already named;
  the verb keeps a named waiting issue out only while the listing shows it untrusted.
  It keeps those out of the agent's record, so a conclusion's line names each once, as `listIntake` in `internal/dobbyengine/intake.go` does.
  The verb also prints the left-out issues a fresh listing still shows open, each marked untrusted where it is,
  since `intakeStart` in `internal/boardcli/intakestart.go` prints only the issues it takes and those waiting today.
  The module drops a failed issue from its memory only when that list lacks it,
  and a named waiting issue once that list no longer shows it untrusted.
  The conclusion handed over carries the failed and waiting issue numbers.
  When no agent starts, the module mails the orch each `waiting` issue the verb prints, once.
  The module returns to the dobby, with the hand-over's outcome, whether an intake conclusion or a listing that started no agent owes triage its line,
  and the dobby sets its owed line as today.
- Tidy: the board-tidy agent stays core and reports at every level.
  Its report carries a removal list, one entry per note with the slug, the note's `revised` as the agent read it, and the landed commit that did its work.
  At `full` the module reads the list, asks `tidy-remove-note` at each listed note's own level and cells, reads each entry again with `lym board get`,
  and removes it with `lym board remove`, its `why` naming the commit,
  only when the entry is a note and no Sketch, unparked, with no outsider text, no `recur`, and the same `revised` the agent read.
  The agent's reading alone stands behind the commit, and that is the bound: no check sees that the commit landed,
  and the board's history is the way back from a wrong removal.
  The agent's prompt keeps the rule that a partly done note is not listed.
  The module keeps in its cache, per report path, what it removed and what it skipped with why, written as each removal succeeds,
  and a report handed over again is mailed from that memory; the memory goes once the mail is out.
  After the removals the module mails the orch the report's path with what it removed, and what its re-check skipped and why;
  the orch takes the rest of the report, its scope changes, partly done notes and filed notes, as the table gives it.
  A tidy that timed out, and a report whose list does not read, go to the orch as their line,
  with the instruction to remove no note and put the report's removals to the operator.
  At `halts` the report goes to the orch.

Bound: the module promotes nothing, files no task and releases nothing itself.
The triage agent's writes are bound by its prompt and the board's refusals, as today.
Rationale: the operator decided that the module owns the board path from note to released task, intake and board tidying,
and that with the module off those steps wait for the operator.
The entry lists promote and release among the module's verbs; here the triage agent the module starts promotes and releases,
and a draft no triage agent made goes to the orch, since its dependencies and holds need a judgement Go cannot make.

### Added after Discussion (parent, 2026-12-16): F25: D8 stands; the module promotes and releases through the triage agent

Decision: D8 holds. The module promotes and releases no entry itself. The triage agent it starts promotes notes and releases the tasks it makes, where release-draft allows it. The module offers every other draft to the orch, which releases it or leaves it. The promote and release line under Open risks goes, and D12's task line stays as the record has it.

Rationale: The operator's list of verbs names what the full path does, not which actor runs each verb. A draft can be held by prose in its body, and a Go test cannot read that prose, so a mechanical release could start work the operator is holding. Starting the triage agent and offering drafts keeps the whole path in lym verbs.

### Added after Discussion (parent, 2026-12-16): Operator-only steps at full reach the operator, never only the orch

Decision: At full, a step only the operator can take, such as lym tenter approve, reaches the operator at once by Slack and as a user note on the board, both naming the exact commands. The run that waits on it is held with that step as its reason, so the stall watch, piecer and chase leave it alone, and other work goes on. Telling the orch in chat never counts as telling the operator.

Rationale: Operator, 2026-12-16: at full the operator is not assumed to be present. Case: area-trial-sandboxes-round-3 waited over two hours for two tenter approvals that surfaced only as a chat line to the orch, while the stall watch, piecer and chase each handed it back to the orch. The board note operator-step-wait-unseen holds the case.

### Added after Discussion (arbiter, 2026-12-16): F13: D2's deferred-round clause states the arbiter prompt's order, not RuleBudget

Decision: F13's premise is false and D2 keeps its rule: a round whose every open BLOCKING finding is deferred while the accept is closed goes to the run's parent at once, because the arbiter's budget rules in contracts/stencils/loom/loom-template-arbiter.md hand such a round on (the rule 'When every one is deferred and the accept is closed, hand on') before the rule that uses the continue, though RuleBudget in internal/arbiterstop/budget.go leaves MayContinue true there. Make two clarifying edits so the record cannot be read as a claim about RuleBudget. (1) In D2's arbiter bullet, replace the clause `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once;` with `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once: RuleBudget in internal/arbiterstop/budget.go closes both options only for the unreadable input and leaves the continue open over the deferred round, as its rows \`live red closes the accept at halts\` and \`deferred blocking closes the accept at full\` pin, but the arbiter's budget rules hand the deferred round on before the rule that uses the continue;`. (2) In the D2, D3 acceptance criterion, replace `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once` with `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once, by the arbiter's hand-on rule, while RuleBudget leaves its continue open`. Change no code rule for this.

Rationale: The round-3 review read RuleBudget alone; the round-3 fixer disputed F13 with the arbiter template's ordered budget rules, and those rules do hand the deferred, accept-closed round on before the continue rule. The record was right but cited RuleBudget next to the claim, inviting the misreading; naming both the rule's source and RuleBudget's own answer settles F13 without changing behaviour.

## Constraints

- Settings defaults, read in the templates at this worktree's base:
  `motif.discussion.interactive` is `false` in `internal/loomengine/motif.yaml`;
  `loom.raddle.auto_approve` is `false` in `internal/loomengine/template.yaml`, whose comment says `halts` and `full` hand the approval to the parent;
  `drift.judge_ask_parent` is `false` in `internal/driftengine/template.yaml`, and the `drift-judge` row forces it on at `halts` and `full`;
  `drift.judge_interactive` is `false` there, and the same row forces it off at `halts` and `full`;
  `beam.orch_wake_batched` is `"landing,lym-settle"` in `internal/dobbyengine/template.yaml`, read today only under `beam.autonomy: full`.
- `stopclass.Settle` in `internal/stopclass/stopclass.go` answers `halts` and `full` alike; its `off` case only skips the operator verdict.
- `lym creel post` signs a post with the caller's pane identity and has no flag to sign as a program (`lym creel post --help` at this base),
  so the module's mail goes through an in-process creel client scoped to its program, not through a verb.
- `lym board intake start` exists, takes no payload, writes the intake record the dobby concludes from,
  and refuses on any machine but the prime's owner (`lym board intake start --help`).
  No `lym board triage` verb exists (`lym board --help`).
- `stall-watch-fixes` reads the `knock-off` row for its second-chase post, and `piecer-hold-own-run` names the `piecer-hold` row.
  Whichever of this run and those tasks lands second carries the other's change onto its own.
  With both landed, a hub at `halts` posts a stall standing after its second chase as a knock-off, idle and row-overrun stalls included,
  and sends the orch the same line while its Slack button is off or its state does not read.
- Every PATTERN entry's rule text stays within 280 characters, the cap `MaxEntryTextChars` sets in `internal/pattern/check.go`.
- `PATTERN-autonomy-table`: no production Go file outside `internal/stopclass` compares a level, the module's wiring check included.
- `PATTERN-config-layers`: the meaning change ships as a reinterpretation run by `hubreconcile`, never a hand edit of a hub's files.
- `PATTERN-child-processes`: the module's `lym` children are logged, waited on and named through `selfexec.LymBinary`.
- `PATTERN-agent-addressing`: the run relay's and the module's senders are lym programs, named through `internal/agentname`.

## Auto-mode assumptions

- D1: `off` goes as a level; an unread level answers `orch` on the three widened rows.
- D3: the run relay carries an operator-only step at every level, and the driver classes a tenter refusal.
- D2: the arbiter accepts a round past its budget whose open BLOCKING findings are all deferred, at every level;
  `drift.judge_ask_parent` defaults to `true`; an unanswered judge's ask halts the run at every level; the knock-off posts at every level.
- D4: no `orch` override on a `halts` cell of the module's rows.
- D5, D6: the run relay is a new core package and sender; the autonomy module keeps its name and package.
- D7: the module takes its input in-process from the dobby.
- D8: the board-tidy agent stays core, the module acts only on its removal list, and the agent's reading is the bound on the commit.
- D9: the stall chain is wholly core.
- D10: the prime's local file is flagged, not rewritten.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D8: a tier1 `boardcli` test checks `lym board triage start` writes the triage record, refuses while any record stands unconcluded,
  refuses off the owner machine, refuses a run agent's session, refuses where the worktree's own level does not run the module,
  leaves out and names a note whose `note-to-task` cell answers no `module`, and refuses when no note is left;
  a tier1 `dobbyengine` test checks the dobby concludes an agent the verb started, and one an older build left in the state record,
  mails the line of an agent past its deadline once and then removes its record,
  and that the board refuses a write of a strand whose record is marked ended.

## Rulings

<!-- lym:ruling arbiter-r1-493d46 -->
- Ruled by arbiter on 2026-12-18, on finding F6, at round 1 at Code-Bouncer of run board-triage-start-verb: Keep the refusal in triageWorktree of a worktree that is neither the prime nor a beam. D8 has the dobby conclude the agent from the record, and only the prime's or a beam's dobby does. Without the refusal, the record of an agent started elsewhere would never be concluded.
<!-- /lym:ruling arbiter-r1-493d46 -->

<!-- lym:ruling arbiter-r2-f70403 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 2 at Code-Bouncer of run board-triage-start-verb: Keep the refusal in triageWorktree of a worktree that is neither the prime nor a beam, as ruling arbiter-r1-493d46 said. D8 has the dobby conclude the agent from the triage record, and only the prime's or a beam's dobby does, so an agent started anywhere else would leave a record that nobody concludes.
<!-- /lym:ruling arbiter-r2-f70403 -->
