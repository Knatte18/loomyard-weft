# Support log — autonomy-levels-rules

## Interview

### Turn 1 — exploration (autonomous; no operator)

Four subagents and direct reads established:

- beam.autonomy takes `false`, `true` and `full`, read per task through `dobbyengine`'s lookup; `unattended` became `full` by a reinterpretation (commit bc7ba275d).
- `internal/stopclass` holds the settlement table for 16 stop classes; level enters only through `Settle`, and `true` and `full` behave alike there.
- Other level branches sit in `arbiterstop`, `loomcli`'s circling accept, the Bouncer's bound, `sheddriver`, `dobbyengine`'s severe, triage and intake code, `loomengine.ApplyAutonomy` and Slack wiring.
  No Go code gates board promotion, release, queue moves or config writes by level; the role text alone does.
- `contracts/orchrole/role-autonomy.md` states each level's rules in prose; nothing renders or checks it against the table.
- Filing a note sends no mail; only the prime's dobby posts a `[dobby triage]` line, under `full`, for bug notes, after an intake conclusion or at the due age.
  It lists bug notes of every beam to the prime's orch, though a beam's orch alone writes its beam's board.

### Turn 2 — design (auto-picks, see ledger)

Settled D1 to D10 by own judgment; every pick is in the ledger.

### Turn 3 — lens review

All six forks returned: interactions, existing-paths, bound-breaker, walkthrough, board-scope, leanness.

- leanness 1 (Open risks repeat other sections): fixed; both bullets cut, the change-description point moved to a `Review:` criterion, Open risks now holds the two parent questions.
- leanness 2 (Auto-mode assumptions restate values): fixed; now lists the picks by decision.
- leanness 3 (Goal restates the entry's list): fixed; list cut, the goal sentence names the `full` purpose.
- leanness 4 (Scope Out carries rationale): fixed; reason dropped, it stays in Rejected alternatives.
- leanness 5 (D4 lists call sites): fixed; list moved to Notes for the plan writer.
- leanness 6 (Notes repeat relevant.md): fixed; only the intake-seam clause kept.
- leanness 7 (D1 rationale is deliberation): fixed.
- interactions 1, walkthrough 4 (held rule has no per-note cadence state): fixed in D8; each tick records its covered notes, full-since and full-left dropped.
- interactions 2, bound-breaker 1 (held notes trigger lines forever): fixed in D8; triggers count fresh notes, outside the held set.
- interactions 3 (D4 sites without D3 rows): fixed; D3 gains Discussion, chase, severe-post and intake rows, D4 adds a row for any other site.
- interactions 4 (D5 drops severe lists the table lacks): fixed; D5 keeps one severe-class list naming its rows.
- interactions 5 (intake conclusion trigger dropped): fixed; D7 and D8 keep it.
- interactions 6, walkthrough 3, bound-breaker 2 (triage_wait_h on a beam's dobby): fixed in D6; a worktree-wide key each dobby reads from its own worktree.
- interactions 7 (glossary `halts` vs Sketch promotion): fixed; "from notes" added in D1 and D10.
- interactions 8 (doc criterion vs migration text): fixed; the criterion exempts a statement of the migration.
- walkthrough 1 (one line cannot carry two levels): fixed in D9; one line per level.
- walkthrough 2 (triage seams prime-only): fixed in D7; triage gets seams of its own on every dobby.
- walkthrough 5, existing-paths 7, bound-breaker 6 (prose alias for old stamps): fixed in D2 and a `Review:` criterion.
- walkthrough 6, bound-breaker 3 (raddle row at `off`): fixed; `setting` verdict naming loom.raddle.auto_approve, and motif.discussion.interactive for the Discussion row.
- walkthrough 7 (count trigger edges): fixed in D8; fresh notes of any cadence count, against the smallest nonzero count among fresh `batch` notes.
- existing-paths 1 (board view shows `on`): fixed in D1.
- existing-paths 2 (bar words and toggle writes): fixed in D1.
- existing-paths 3 (old triage state on disk): fixed in D8; a pre-change record counts as no triage yet.
- existing-paths 4, bound-breaker 7 (beam dobby memory, upgrade): fixed in D7; the first triage holds, accepted, the full sweep takes them.
- existing-paths 5 (board view lacks triage keys): fixed in D6.
- existing-paths 6 (more `.On()` readers, orchengine's int enum): fixed; D1 replaces the int enum, the readers join the Notes list and D4's row rule.
- bound-breaker 4 (unread level fallback): fixed in D3; each row names its unread level, `full` for accepts, `off` otherwise.
- bound-breaker 5 (no triage how-to at `off`): fixed in D9; `role-triage.md`, read on any triage line.
- bound-breaker 8 (immediate bound conditions): fixed in D8; holds while the dobby runs and no adopt hold stands.
- board-scope 1 (`halts` and "design"): class `decision`; recorded in Open risks as a parent question.
- board-scope 2 (`full` and motif tasks): class `decision`; recorded in Open risks as a parent question.
- board-scope 3 (loomyard's triage_types): fixed in D6; the operator or the hub orch sets it, never the run.

## Rejected alternatives

- Go refusals of the orch's board writes by level: lym cannot tell an orch write made on the operator's word from one the orch made alone; an `operator_word` payload field would only move the trust into a string.
- A new leaf package for levels and actions beside `stopclass`: two tables would be what the glossary says is one.
- One nested beam.triage map: the per-task lookup reads top-level values; four scalar keys fit it unchanged.
- Triage left in the prime's dobby, posting to each beam's orch over creel: the beam's dobby already runs on the beam's owner machine and posts to its orch.
- A template cadence of `off`: hubs at `full` would lose today's bug triage.
- beam.triage_wait_h as a fifth per-task key: the orch reads it from its own worktree, and a per-note due age adds lookups without a use the entry names.
- One mixed triage line with two groups: the notice stamps one level, and the orch settles a line under its stamp.
- Letting `full` make projects or set profile `wide`: a project spans several tasks and `wide` is a resource choice, which the entry does not hand to `full`.
- Layers accepting `true` and `false` as aliases forever: two spellings per level would keep the vagueness the entry removes.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 Name of the middle level? Auto-pick: `halts`, the operator's proposal; `off` for `false`.
- Q2 Where does the action table live? Auto-pick: rows in `internal/stopclass` beside the stop classes, one table.
- Q3 Which actions and verdicts? Auto-pick: D3's table, restating today's role text and Go branches.
- Q4 Enforce board actions in Go? Auto-pick: no; render the table into the role text and make every existing Go branch ask it.
- Q5 How do docs stay in step? Auto-pick: the role file renders the table at write time; `docs/overview.md` holds a marked copy a test compares.
- Q6 Cadence setting shape? Auto-pick: four per-task keys, beam.triage_cadence, beam.triage_types, beam.triage_batch_min, beam.triage_batch_count.
- Q7 Cadence defaults? Auto-pick: `batch`, `[bug]`, 60 minutes, 10 notes.
- Q8 Triage below `full`? Auto-pick: yes, asking for proposals; the cadence is level-independent per the entry.
- Q9 Which dobby triages a beam's notes? Auto-pick: the beam's own dobby, posting to the beam's orch.
- Q10 Old values in stamped records? Auto-pick: one alias reader for stamped records, and the same mapping in the role text; layers take only new names.
- Q11 Level read when it does not read? Auto-pick: per row; `full` for accepts, `off` otherwise, as today's two readers do.
- Q12 Where does triage_wait_h come from on a beam? Auto-pick: each dobby's own worktree value.
- Q13 Does design at `halts` cover run-level design calls? Settled by the parent: no; the orch keeps `lym loom decision add` and an agent's design question at `halts`.
- Q14 May the orch at `full` make a motif task from a note that needs a Discussion? Settled by the parent: yes; projects and profile `wide` stay the operator's.
