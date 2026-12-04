```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack every bound, guard, guarantee and existing-code claim in the decision record.

**Claims attacked**
- D3: an unread level reads `full` for the accept rows and "fails closed as the Bouncer's bound does". **Broken** for the clean-accept row.
- D3: the verdicts are "today's role text and Go branches made explicit". **Broken** for the queue-move row.
- D3: the per-worktree config / `run_settings` row is `orch` at `halts` and `full`. **Broken**: no bound is stated, and the orch can raise its own level.
- D3: the chase row reads `none`/`lym`/`lym` and the severe-post row `none`/`none`/`lym`. Held (`internal/dobbyengine/severe.go:280-286,591-600`).
- D3/D4: the budget accept is open at `halts` alone. Held (`internal/arbiterstop/budget.go:47`).
- D6: the triage_types write for loomyard is not a hub-wide config write. Held: beam is not on `lym config --help`'s hub-wide list.
- D7: a beam's dobby posts to its own worktree's orch. **Broken** against the existing post path.
- D7: a beam dobby's first triage holds every covered note, and "at `full` the orch's sweep takes them". **Broken** below `full`.
- D8: `immediate` arrives at most one idle ceiling after filing, while the dobby runs and no adopt hold stands. Adopt-hold part held (`loop.go:886`); the time bound is **broken**.
- D8: the gap bound and the idle ceiling exist as fixed code values. Held (`triage.go:17-26`, `loop.go:28-29`).
- D8: the held set takes a note "created before the last recorded tick started and not covered at that tick". **Broken** for a chain that failed to read.
- D8: a pre-change state record counts as no triage. Held as stated; the consequence is under finding 7.
- D8/D9: a failed post retries, and a note leaves the fresh set only once its line posts. Held per note.
- D2: old stamped values read through one alias reader, and layers take only the new names. Held. The machine-local rewrite runs once per machine behind a marker (`hubreconcile/reinterpret.go:137-153`).
- D2 acceptance criterion: "the walk mails the prime orch once". **Broken** against the precedent's two notices.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md:56,64`
   The unread level `full` fails open for the row "accept a review round with no open BLOCKING finding and a green gate".
   - That row is `operator` at `off` and `orch` at `full`, so an unread level hands the accept to the orch alone.
   - So the claim "fails closed as the Bouncer's bound does" is false for that row.
   - Evidence: `circling.go:390-395` reads an unread level as `full` only to bound the BLOCKING and red-gate accepts.
   - Fix: make each row's unread level its most restrictive column: `off` for the clean-accept row, `full` for the BLOCKING and budget rows.

2. MEDIUM · design · `decision-record.md:73,92`
   "move a task in the start queue" at `full` = `orch` is a new permission, not today's role text.
   - `contracts/orchrole/orch-role.md:42` says a move with `lym board queue` happens "only on the operator's word", and `role-autonomy.md` makes no exception for it.
   - This contradicts D3's rationale that only the triage cadence changes what a level allows.
   - It is also a new orch-alone edge with no stated bound: which tasks it may reorder, and whether its own beam's only.

3. MEDIUM · design · `decision-record.md:79`
   "set a per-worktree config key or a task's `run_settings`" = `orch` at `halts` states no bound.
   - beam.autonomy is itself a per-worktree key and a `run_settings` key.
   - So an orch at `halts` can set its own worktree, or a task, to `full`, and with that take the `full` column: releasing darn tasks from notes and drafts, and moving the queue.
   - It can also flip beam.triage_cadence.
   - Fix: state the bound, for example that beam.autonomy and the four triage keys stay `operator` at every level.

4. MEDIUM · design · `decision-record.md:151-155`
   D8's third held rule drops today's carry-over for notes whose chain did not read.
   - Today, `triage.go:61-74` (`recordedBugNotes`) keeps a note whose `LevelUnread` was set if the last tick held it as a bug note. `triage.go:161` then exempts it.
   - D8 records only the notes "covered at it". A note whose chain read fails on tick N (types, cadence or level unread) is not covered at N.
   - Every later tick then holds it forever. Counterexample: one transient chain-read failure for a project holds every note under it permanently.
   - The record is silent on this case.

5. MEDIUM · design · `decision-record.md:131,136`
   D7 posts "to its own worktree's orch", but today's post walks to the nearest live orch.
   - `dobbyintake.go:62` posts through `orchcli.NotifyFromScoped` → `nearestOrchStrand(from, OrchLive)` (`internal/orchcli/notify.go:68-69`).
   - With the beam's orch down, reusing that path lands the beam's line on the parent's or the prime's orch. That is the cross-beam ask D7's rationale forbids.
   - The record does not say the post must refuse a walk past its own orch, nor what the fresh set does while that orch is down.

6. LOW · consistency · `decision-record.md:159`
   "At most its idle ceiling after the note is filed" does not hold.
   - While a run is in flight the loop waits the probe interval (`loop.go:983-991`).
   - The probe interval is `notice_probe_s` (default 30s, `dobbydeps.go:80,436`), floored at 1s but with no ceiling. A value above 60s exceeds the idle ceiling.
   - The code's own bound is `max(idleCeiling, probe)` (`triage.go:21-25`), plus the tick's own run time.

7. LOW · design · `decision-record.md:134,158`
   Held notes below `full` are never triaged.
   - The justification "at `full` the orch's own sweep still takes them" covers `full` alone.
   - On upgrade, a pre-change record holds every covered note. A beam dobby's first triage does the same.
   - In a hub or beam at `halts`, those held notes never reach a proposal line, and no sweep takes them.

8. LOW · consistency · `decision-record.md:210`
   The criterion "the walk mails the prime orch once" conflicts with the precedent.
   - The precedent mails twice: the hub-wide reinterpretation mails, and the once-per-machine local carry mails again through `notifyCarried` (`hubreconcile/reinterpret.go:137-153`).
   - D2 says the rename "runs the way the `unattended` rename runs today", which would send both mails.

No throwaway repositories created.

**Tool calls**
1. Grepped `orch-role.md` and the `role-*.md` files for queue and config rules: the context lacked the queue-move rule.
2. Grepped `orch-role.md` for config/autonomy, `loop.go` for the probe interval, and `dobbyintake.go` for the post target: needed for the D7 routing and the D8 bound.
3. Grepped for the `notice_probe_s` default and `NotifyFromScoped`: needed for the D8 bound and D7's route.
4. Read the probe default and `nextWait` in `loop.go`: needed for the D8 `immediate` bound.
5. Read `carryAutonomyFull` in `hubreconcile/reinterpret.go`: needed to check D2's walk claim and the "mails once" criterion.
