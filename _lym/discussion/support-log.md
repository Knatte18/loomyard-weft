# Support log: autonomy-module

## Interview

### Turn 1 — exploration (autonomous, no operator)

The board entry, the `autonomy` project and `lym loom peers` were read.
No `Decision for autonomy-module:` note exists, and no peer touches the autonomy code.
Three explore subagents reported on:

- how `role-autonomy.md` reaches the orch: rendered at every level, read by the orch at `halts` or `full`, and never re-pushed on a level change;
- what the dobby does at `full`: the piecer, the triage agent, intake and knock-offs, all asking `stopclass.Decide`;
- the settlement table, the arbiter's budget and hard-cap rules, ruling notes, upkeep notes and who records `No test seam`.

I read `role-autonomy.md`, `role-cold-agents.md`, `PATTERN-autonomy-table`'s background, the action table, `orchroute`'s doc and `parentReceiver`.

### Turn 2 — design, auto-picked

Every question in the ledger was settled by auto-pick, since no operator answers in this mode.

### Turn 3 — lens review

Every lens returned a report.
Duplicates across lenses are merged into one line each.

- interactions, existing-paths, bound-breaker, walkthrough (BLOCKING): the reroute missed halt and row notices, which resolve through `orchroute.FromPair`, `From` and `Destination`, and the dobby's own lines to the orch.
  Fixed: D3 now applies one rule to every orchroute resolution for a run's post, and D1 now takes the dobby's lines in process.
- leanness, existing-paths, bound-breaker: the claim that halt notices go through `orchroute.Asker` was false.
  Fixed: Constraints now state the fact from `internal/orchcli/notify.go`, and the plan-writer note is cut.
- walkthrough (BLOCKING): a forward breaks creel's one-delivery line limit.
  Fixed: D4 mails one line naming a file under `.lym`.
- interactions: the reroute compared a level outside `stopclass`.
  Fixed: a new row, `autonomy-route`, with an acceptance line.
- interactions, bound-breaker: a program stays a receiver after its dobby dies, so posts could strand.
  Fixed: D3 routes to the module only while its dobby is live, and EnsureLive drains the mailbox on restart.
- interactions: the module's own hold notice could loop back to it.
  Fixed: D3 never reroutes a post signed as the module.
- walkthrough: D3 picked the module by the orch the walk reaches, not the dobby that drives the run.
  Fixed: D3 picks the run's own dobby.
- walkthrough: the reply relay kept no durable state across a restart.
  Fixed: D4 keeps a tolerant record through `internal/state`.
- walkthrough: rerouted posts with no row got no instruction.
  Fixed: D1 and D4 forward them for information.
- existing-paths, leanness: the question chase was left as an open risk.
  Fixed: researched (`chase.go` starts the chase at the holder's read; the knock-off reads by the asker's slug), and settled in D3.
  The risk line is dropped.
- bound-breaker: an agent could close the quote fence.
  Fixed: D4's fence is longer than any backtick run in the message.
- interactions, existing-paths: `darn-from-triage` stayed `orch` at `full`.
  Fixed: D8 flips it.
- interactions: the sweep could bundle a live ruling note.
  Fixed: D8 skips notes titled `Decision for <slug>:`.
- interactions (LOW): the tidy agent removing a note mid-merge.
  Fixed: D8 drops it from its group.
- bound-breaker, walkthrough: module labels had no source.
  Fixed: D8 names the board config's vocabulary, as `internal/loomcli/raddlecontext.go` reads it.
- bound-breaker: D6 removed parent decision notes for a task that only left the board.
  Fixed: removal waits for a landing.
- bound-breaker (LOW): duplicates by title alone dropped distinct rulings.
  Fixed: duplicates need equal titles and bodies.
- bound-breaker: an older orch's stale role file could race the module's release.
  Fixed: D5 re-reads the draft's status and drops a refused release, and `RenderRoleFile` deletes stale copies.
- existing-paths (LOW): stale role files linger.
  Fixed: same change as the line above.
- bound-breaker: D10's hard-cap case arrives as a `settle: operator` halt, not a hand-on, and a refused hold had no rule.
  Fixed: D10 takes both triggers, and the knock-off stands alone on a refused hold.
- existing-paths: D12's settle-time recheck did not reach the piecer and triage settles.
  Fixed: D12 limits the recheck to the answerer and keeps the piecer and the triage agent under the rows they started with.
- bound-breaker: D3 was unclear on the caller and the level's source.
  Fixed: D3 requires the post to carry the run's task slug, reads the level through the per-task lookup, and excludes beam and prime posts.
- board-scope, bound-breaker: the glossary's **task** line goes stale.
  Fixed: D13 changes it, and its review criterion names it.
- board-scope (LOW): D9 covers only tidy-filed dead-code notes.
  Fixed: Goal and D9 say so, and other `bug` entries go through D4.
- leanness: duplicate Auto-mode assumptions and generic PATTERN constraints.
  Fixed: both cut.
- leanness: the D6 criterion's blank lines.
  Fixed: flattened.
- leanness: Rationale filler in D5 and D13.
  Fixed: trimmed.
- leanness (LOW): cut the Goal's list of seen calls.
  Rejected: it is the entry's coverage map, which board review reads.
- leanness (LOW): shrink Scope In.
  Partly fixed: it is condensed, and the files stay named so Out reads against them.
- leanness (LOW): fold Interview Turn 2 into the ledger.
  Rejected: harmless.

## Rejected alternatives

- **Move the piecer, the triage agent, intake and the knock-off post into the new package.**
  Rejected: they already ask the table and work, so moving them changes no behaviour, and the plan grows.
  The module reaches them through seams.
- **Keep run messages going to the orch, stamped with a `settle:` verdict.**
  Rejected: the orch would still act by level, and no call would leave the orch for a cold agent.
- **Re-inject `role-autonomy.md` into a running orch on a level change.**
  Rejected: it fixes the timing only, and the orch keeps every mechanical call.
- **Raise `budget-accept` to `lym` at `full`.**
  Rejected: at `full` the table holds an accept over an open BLOCKING finding by design (commit `8564908b9`).
  Holding the run (D10) keeps that guard.
- **lym records `No bug fixed` for a dead-code run.**
  Rejected: lym cannot tell a dead-code run from a body it does not parse.
  Filing the note as `enhancement` removes the call at its cause.
- **Widen the piecer to answer questions.**
  Rejected: the piecer runs only run-control verbs on run notices.
  A question needs the run's records and a reply relay.
- **Reroute only at `orchroute.Asker`.**
  Rejected after lens review: halt and row notices resolve through other orchroute rules, and the dobby's own lines use none.
- **Mail the forward's full text on one creel message.**
  Rejected: creel refuses a message longer than one hook delivery.
- **Have the module promote notes itself.**
  Rejected: grouping notes by package needs judgment, and the triage agent already holds those rules.

## Review rounds

_No rounds yet._

## Question ledger

1. Where does the module live? Auto-pick: a new package, `internal/autonomyengine`, run by every dobby (D1).
2. Which sender name does it use? Auto-pick: `<shortname>:AUTONOMY`, scoped per beam like `DOBBY` (D2).
3. How does a level-dependent item avoid reaching the orch bare? Auto-pick: route every orchroute resolution of a run's post to the run's own dobby's module by a new `autonomy-route` row, and take the dobby's own lines in process (D1, D3).
4. What does the orch receive? Auto-pick: mail whose instruction comes from a stencil, with the original message quoted as data, plus a reply relay (D4).
5. Does the module cover `halts` as well? Auto-pick: yes, since the entry asks for the same orch at every level. Raised under Open risks.
6. Ruling notes. Auto-pick: a new row, lym at `full`. Stale notes go once their task lands, and duplicates go by equal title among arbiter notes (D6).
7. Tidy agent removals. Auto-pick: a new row, the tidy agent at `full` (D7).
8. Upkeep notes to tasks. Auto-pick: the triage agent bundles them on a sweep line, and lym releases them with a mechanical `depends_on` (D8).
9. `No test seam` for dead code. Auto-pick: file dead-code notes as `enhancement` (D9).
10. Budget and hard-cap escalations at `full`. Auto-pick: lym holds the run and posts a held line, and the table is unchanged (D10).
11. Measurement calls and trial questions. Auto-pick: a new cold agent, the answerer, with keys `beam.answerer` and `beam.answerer_timeout_min` (D11).
12. A level change mid-item. Auto-pick: the level is read per item, and the mailbox is drained to the orch at `off` (D12).
13. New terms. Auto-pick: the glossary gets "autonomy module" and "answerer" (D13).
