```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tried to break every bound, guard, guarantee and claim about existing code that the discussion record states.

**Claims attacked**
- D3 Bound, "no write of the orch raises a level": **broken**, through the task's run profile (finding 1).
- D3 Bound, "or changes when its own notes reach it": **broken**, through beam.triage_wait_h (finding 2).
- D3 and D4 unread level (`full` for the two held-accept rows, `off` for the rest) against today's readers: **held**.
  - `circling.go:390-396` reads an unread level as full.
  - `wiring.go:972-976` makes the driver's relay read full when the level is unread.
  - `hubgeom.Autonomy`, the `.On()` readers and `severe.go:276` read it as off, or as no chase.
  - The arbiter budget closes at anything but true (`arbiterstop/budget.go:47`).
  - No row fails open.
- D2 claim that the old values migrate "the way the `unattended` rename runs today": **broken** for YAML and JSON booleans (finding 3).
- D2 Bound, that the alias reader serves stamped records alone: **held** as a statement of design.
- D7, "a post never walks to an ancestor orch": **held** as a stated new seam. Today's seam does walk (`orchcli/notify.go:68-69` → `orchroute.From`), and the record knowingly replaces it.
- D7 and D9 ownership of a note under a done beam: **held**. `boardengine.ParentBeam` skips a done beam (`parentbeam.go:32`), so the note falls to the next open beam or to the prime.
- D8 held rules, first triage and gap: **broken** for a note whose chain does not read at that tick (finding 4).
- D8 bound on `immediate` (tick bound, dobby running, no adopt hold): **held**. Triage is gated on `!d.adoptHolds` inside the tick (`loop.go:886`).
- D8, "a failed post is retried, the note leaves the fresh set only once its line posts": **held**, the same shape as `triage.go:206-215` today.
- D3 rationale, "what a level allows changes only by the triage cadence … and by the bound": **broken** by the added entry that lets `full` make motif tasks. D3's table still shows row "make a motif task or a project, or set profile `wide`" as operator at every level. That belongs to the handler's prior-finding check (F13), so I file no finding for it.

**Findings**

1. **BLOCKING · design · `_lym/discussion/decision-record.md:100` (D3 Bound)**
   - The bound says no orch write raises a level, but the orch can still raise a task's level by choosing its profile.
   - Batten's Seed-Child writes the profile's recipe block into the pair's local config layers (`internal/runprofile/doc.go:14-17`).
   - Profile blocks do hold beam.autonomy: `dobbyengine.ReinterpretProfileAutonomyFull` (`reinterpret.go:194-205`) rewrites it there.
   - The per-task lookup reads a task worktree's own local file first (PATTERN-config-layers, per-task section).
   - Counterexample: a profile `overnight` whose darn block sets `beam: {autonomy: full}`. An orch at `halts` writes a task's `profile` field to it, or an orch at `full` picks it when it makes a darn task. The run then seeds at `full`.
   - The same route carries the four triage keys into a task's chain.
   - D3 has no row for choosing a task's profile, apart from profile `wide`.
   - Fix: add a row "set a task's profile to one whose block sets beam.autonomy or a triage key", operator at every level, or extend the bound and the role text to cover it.

2. **MEDIUM · design · `_lym/discussion/decision-record.md:100` (D3 Bound) and `:135` (D6)**
   - "changes when its own notes reach it" does not hold. beam.triage_wait_h stays a worktree-wide key, which the row "set any other per-worktree config key" gives the orch alone at `halts` and `full`.
   - That key decides two things:
     - when D8 lists a note due (`decision-record.md:164`);
     - when D9 lets the orch's sweep take a covered or held note (`:197`).
   - Counterexample: an orch at `full` sets beam.triage_wait_h to 0 in its beam.yaml. Its next sweep takes every covered note, held ones included, without waiting for a line.
   - Fix: add beam.triage_wait_h to the operator-only config row, or narrow the bound's wording.

3. **MEDIUM · design · `_lym/discussion/decision-record.md:42-45` (D2)**
   - The precedent's string checks pass over `true` and `false`, which are booleans in YAML and in board JSON.
   - Three of the precedent's paths type-assert the value as a string:
     - `RenameWorktreeValues` (`reinterpret.go:321-323`);
     - `RenameRunSettingsValues` (`:366-367`);
     - `CarryAutonomyFull`, which compares to the string `"unattended"` (`:166-167`).
   - So a worktree beam.yaml, a board run_settings entry or a machine-local file holding boolean `true` is never renamed.
   - The new check then refuses that value, and the level reads `off`.
   - Only `rewriteHubFile` (`:422`) and `renameProfileValues` (`:226`) match on `node.Value`, so a boolean is caught there.
   - The record states no boolean read.
   - Fix: state in D2 that each rename matches the boolean values as well as the text `unattended`.

4. **LOW · design · `_lym/discussion/decision-record.md:170-178` (D8)**
   - The first-triage hold and the gap hold can each be escaped by a note whose chain fails to read at that one tick.
   - Rule 170 says such a note is neither listed nor added to the held set at that tick.
   - At the next tick the note was "not read at all" by the last recorded tick. Rule 178 then makes it fresh, because the first triage and the gap now lie behind it.
   - Counterexample: a note already on the board before the upgrade, whose chain fails at the first tick after it, is listed as new on the following tick.
   - Fix: a note unread at the first triage or at a gap tick is held when it next reads.

Tool calls:
1. `reinterpret.go:410-445` (`rewriteHubFile`) and a grep of runprofile for beam keys: the hub-file rename's boolean handling was not in context.
2. Grep of runprofile run_settings consumers: how a profile's block reaches a task was not in context.
3. `runprofile/doc.go:1-30`: Seed-Child writing the profile block into the pair's local layer was not in context.
4. Grep of boardengine for parent_beam writers: whether notes are re-parented when a beam ends.
5. Grep of ParentBeam assignments: to find where parent_beam is derived.
6. `boardengine/parentbeam.go` `ParentBeam`: whether a done beam still owns its notes.

No throwaway repositories were created.
