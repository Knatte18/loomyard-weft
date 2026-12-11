# Support log — autonomy-presence-levels

## Interview

The session ran autonomously, with no advisors.
Every question below was settled by an auto-pick, recorded in the question ledger.

### Turn 1 — exploration

The board entry, the touching entries `escalation-forward-settled` and `raddle-files-rel-followup-772b50`, and recent commits were read.
No `Decision for autonomy-presence-levels:` note exists.
The follow-up note `autonomy-levels-followup-952e81` that commit 903ebe180 named is no longer on the board.

Four explore subagents mapped:

- the settlement table's rows, verdicts and callers;
- the Slack relay's outbound and inbound paths and the knock-off posts;
- the orch prose that states autonomy rules;
- the autonomy module, the circling accept path and the beam config.

Key facts:

- Every orch-facing row at the levels where the orch decides has no production caller of `stopclass.Decide` and is enforced by prose alone.
- `accept-held` is `held` at `full`, and `internal/loomcli/circling.go` refuses an accept there.
- `contracts/orchrole/role-run-calls.md` tells the orch to drop a task to `halts` in its local layer around such an accept.
- The Slack reply hook posts every reply opening `[operator]` at `halts` and `full`, while the role also has the orch post each knock-off with `lym creel post`.
- beam is per-worktree, `beam.autonomy` is CategoryNone, and beam has no per-name map yet.
- Raddle has filed its tasks released since commit 4b3bfd58d.

### Turn 2 — design picks

Each open point of the entry was settled by an auto-pick: Q1 to Q9 in the ledger.

### Turn 3 — lens review

All six lens forks returned a report.
Findings, merged across lenses:

- existing-paths F1 and F2 (BLOCKING): the Bouncer's escalation hung on `accept-held` reading `held`, and failed open once the unread column moved. Fixed: new row `blocking-escalate` (D2).
- existing-paths F2, walkthrough 2, bound-breaker 6, interactions 3: `accept-held`'s unread column at `off` lets an accept over BLOCKING pass when the level did not read. Fixed: each row's unread field becomes a verdict, `held` for `accept-held` (D9).
- existing-paths F3: the other `held` readers were unnamed. Fixed: D2 names the four readers.
- bound-breaker 1 (BLOCKING), existing-paths F4, walkthrough 3, bound-breaker 2, interactions 4: overrides read from task worktree files go stale and let a run widen its calls, and the bound over the orch's writes was overstated. Fixed: D8 reads beam and prime files only and states the text-only bound honestly.
- existing-paths F5: the key must not be a per-task key. Fixed in D8.
- walkthrough 1 (BLOCKING), bound-breaker 4, interactions 5 and 6: a prompt mark misses mail delivered mid-turn and can go stale. Fixed: D5 keys the reply on creel's delivery, and every turn end clears it.
- walkthrough 4, bound-breaker 3, interactions 1: `knockOffHeader` parses only the knock-off opener. Fixed: D6 widens the one parser to all four openers.
- walkthrough 5: the posted text may carry the relay's envelope. Fixed: D6 has the parser strip it.
- walkthrough 6, bound-breaker 10: the page shows the root only and a hand edit does not re-render. Fixed: D11 states both.
- bound-breaker 5: the enforcement scan form was unstated. Fixed: D7 names the reference scan and its bound.
- bound-breaker 7: circling's way forward names a level change. Fixed: D2 has it name the override.
- bound-breaker 8, interactions 2: the D1 criterion was false against the reinterpretation renames. Fixed: the criterion is reworded.
- bound-breaker 9: reminders run only while the presence is slack. Fixed: D4 states it.
- interactions 7: the `halts` glossary line contradicted D3. Fixed in D12.
- board-scope 1: `adopt` and `set-triage-keys` stayed with the operator with no reason. Fixed: D2 names the kind each kept row falls under.
- board-scope 2: the departure from the entry's render mechanism was unstated. Fixed: Constraints names PATTERN-autonomy-module as winning.
- board-scope 3: relay notices and bridge posts were unmentioned. Fixed: D5 states that they are plumbing outside the rule.
- board-scope 4: the peer's state was outdated. Fixed in Open risks.
- leanness 1, 3: the standing-rule mapping and the list of kept rows. Fixed: the mapping is cut to its requirement, and the list is replaced by the kinds.
- leanness 2, 4, 5: rejected alternatives in D10, D3 and D11. Fixed: cut.
- leanness 6, 7, 9: duplicate constraints and notes. Fixed: cut.
- leanness 8: the Goal previewed the scope. Fixed: trimmed.
- leanness, outside its lens, on beam.autonomy staying CategoryNone: rejected as out of scope. The entry does not ask to change the level key's category, and Scope Out names it.
- leanness, outside its lens, on the tally in turn 1: fixed.

## Rejected alternatives

- **Moving `cancel` to the orch at `halts`.** Cancelling decides whether the work happens at all, which is scope, and the operator kept scope.
- **Moving `task-from-note` or `release-draft` to the orch at `halts`.** The orch would make or release work the operator never approved.
  The operator's rule covers only notes they approved, and the `operator` verdict already covers acting on their word.
- **A new row for releasing raddle-filed drafts.** Raddle already files them released.
  The parked remainder is the note `raddle-files-rel-followup-772b50`'s.
- **Reporting every orch call.** Routine accepts and decision adds would bury the calls that carry judgment.
- **Rendering the resolved cells into the orch role at launch.** An override would leave the role stale until relaunch, and the prompt would vary by level, against PATTERN-autonomy-module.
- **Code enforcement of orch-decided rows.** A verb cannot tell the operator's word from the orch's own call, so a refusal would block the operator's own approved steps.
- **Reading overrides from `run_settings` or the local layer.** The orch writes both, so it could widen its own calls.
- **Whole-map resolution, nearest place sets the whole map.** One beam changing one cell would drop every cell the prime set.
- **An answer id on each knock-off.** The header with slug and key already identifies the item, and a Slack thread ties the answer to it.
- **Narrowing Slack at `off` as well.** The `slack-operator-only` row gives nothing at `off`, and the entry asks about the autonomous levels.
- **A README section for the resolved table.** The table has some sixty rows, and a page of its own keeps the README's settings table short.
- **A time-out that releases a waiting knock-off.** The operator decided the item waits however long it takes.
- **Marking a reply turn by its prompt.** Mail delivered mid-turn never becomes a prompt, so the answer would miss Slack.
- **Reading overrides from a task worktree's beam.yaml.** The file is a copy from the fork, so it would freeze cells in running tasks and let a run widen its own calls.
- **A code guard refusing the override key from an orch strand.** The operator's own `!` commands in the orch pane run in that strand, so the guard would block the operator too.
  D8 refuses a task strand's worktree-layer write of the key instead, and lets every orch strand through.
- **A relay filter on the knock-off openers.** The turn-end hook posts the orch's replies to the relay from the orch strand, so the filter would drop the replies with the status lines.
- **A two-level override key `<action>.<level>`.** `configengine` takes a nested key under a per-name map only through a template entry, which would itself read as an override.
- **A `held` override of `accept-held` at `off` or `halts`.** There neither the Bouncer's escalation nor the hold acts on `held`, so lym's accepts would still pass the round.
- **Keeping the Bouncer's escalation on `accept-held`.** Once the orch takes the accept at `full`, lym would accept over BLOCKING past its budget.

## Review rounds

### Round 1

The review raised six BLOCKING, seven MEDIUM and three LOW findings; every premise held against the code.

- F1: D5 keeps the relay unfiltered, states the narrowing as a rule of what is sent with its bound, and D4's reminders still post.
- F2: D2 splits the Bouncer's hook; the hard-cap operator-alone mark asks `accept-held`, its fifth reader.
- F3: D8 allows `held` on `accept-held` at `full` only.
- F4: D8's key becomes `autonomy_cells.<action>@<level>`, a one-level per-name map of scalars.
- F5: D8 states the true bound and refuses a task strand's worktree-layer write of the key.
- F6: D9 answers each overridable cell's narrowest allowed verdict while an override place is unread.
- F7, F11: D6 pins the Slack facts and makes the header reader one exported parser in `internal/creelengine`, legacy opener included.
- F8: D5 names creel's `read` event as the pending answer's source, the hook's turn-end record and the interrupted-turn bound.
- F9: D7 makes a row `code` only when Go acts on every cell.
- F10: D8 lists the key in the landing notice's unnamed beam keys.
- F12 to F16: circling's two ways forward, the missing criteria, D3's wording, `tidy-remove-note` and commit b9333ae2c.

## Question ledger

- Q1 (auto-pick): Which cells move at `halts`? `accept-held`, `scope-note` and `queue-move` move to `orch, reports`.
  The operator keeps scope, new directions, hub config, heddle and deploy, and unapproved work (D2).
- Q2 (auto-pick): How do the standing rules map? Raddle release has landed already, follow-up notes are `scope-note`, and an approved note's task is the `operator` verdict (D2).
- Q3 (auto-pick): How much does the orch report? One pane line for the run-level rows with judgment, at both levels, and never on Slack (D3).
- Q4 (auto-pick): What does a waiting item hold at `full`? Only itself: its run or its entry's step, with no time-out (D4).
- Q5 (auto-pick): What goes to Slack? Knock-offs posted explicitly, and the replies of turns marked as answers to the relay's operator mail (D5).
- Q6 (auto-pick): How does an operator answer reach its item? A thread reply quotes the knock-off's header, and the orch settles on the operator's word (D6).
- Q7 (auto-pick): How is enforcement declared? A per-row field, `code` or `text` with a file, held by a test (D7).
- Q8 (auto-pick): What may be overridden, and how? Per cell, from beam and prime files only, Guard, with an allowlist per row.
  `set-autonomy`, `profile-or-project`, `end-review` and the machinery rows are closed (D8, D9).
- Q9 (auto-pick): Where does the readable overview live? `AUTONOMY.md` in Bolt, rendered by the board and linked from the README (D11).
- Q10 (auto-pick): How do the role and stencils follow overrides? They name row ids and read `lym beam autonomy` (D10).
