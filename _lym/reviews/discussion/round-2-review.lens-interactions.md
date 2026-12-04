```yaml
lens: interactions
outcome: reported
```

Interactions lens review of `decision-record.md` and `support-log.md`, run against the code in the inherited reading manifest.

Pairs checked:
- D1 × D2 (level names declared in `stopclass`, alias reader in `stopclass`): held.
- D2 × D3/D4 (a refused old value reads as a failed read, then each row's unread column): held.
- D3 × D4, circling accepts (unread `full` gives `held` and a refusal; clean accept unread `off` gives `operator`, and the verb acts as today): held.
- D3 × D4, arbiter budget row (`none`/`lym`/`none`, unread reads `off`, so closed as today): held.
- D3 × D4, driver `AwaitsOperator` (`loomcli/wiring.go:972`, unread reads full) against the accept rows' unread `full`: held.
- D3 × D4, severe chase and post rows against `severe.go` (an unread level means no chase and no post): held.
- D3 config-row Bound × D6/D8/D9 (beam.triage_wait_h, a worktree-wide key): broken (F-A).
- D3 Bound × D6/D7 (each note's level and cadence read over its board chain): broken (F-B).
- D3/D5 table renderer in `stopclass` × the Constraints PATTERN-leaf-packages and PATTERN-config-key-names: broken (F-C).
- Added entry "Full makes motif tasks…" (parent) × D3 split-perch row and Scope Out: broken (F-D).
- Added entry (parent) × added entry (arbiter) on projects at `full`: broken (F-E).
- Both added motif entries and the added halts entries × D3 row line 85, Open risks, the D3 acceptance criterion, the support log's Rejected alternatives and Q13/Q14: broken (F-F).
- D6 × D7 (per-note keys over the chain; triage_wait_h from the dobby's own worktree, and the orch is that worktree's): held.
- D7 × D8 (own state record, first triage holds every covered note, a pre-change record counts as no triage): held.
- D7 × D8 (intake conclusion trigger stays with the prime's dobby): held.
- D8 × D9 (fresh set leaves per posted line; one line per level): mostly held; spurious lines in F-G.
- D8 × D9 sweep (a due line at triage_wait_h and the full sweep at triage_wait_h agree): held.
- D8 unread-chain rule × D3 unread-column rule (D8 lists no unread note, which is stricter than the row's `off` column): held.
- D9 × D3 (the darn-from-triage row decides the ask; unread reads `off`, giving a proposal): held.
- D9 × D5 (`role-triage.md` read at every level, `role-autonomy.md` only while autonomy is on): held.
- D1 × D6 (board settings view shows halts plus cadence and types): held.
- D8 acceptance criteria × D7/D9 ("never listed" against the full sweep taking held notes): held.

Findings:

**F-A. BLOCKING, design, `_lym/discussion/decision-record.md:100`**
- Summary: D3's Bound claims no orch write "changes when its own notes reach it", but the last config row still lets the orch at `halts` and `full` set beam.triage_wait_h, which D6 keeps worktree-wide. That key decides D8's due trigger and the age at which D9's full sweep takes covered and held notes. An orch at `full` that sets it to 1 takes every covered note past an hour, bypassing triage_cadence, triage_batch_min and the held set.
- Evidence:
  - `decision-record.md:87-88,100` (the config rows and the Bound)
  - `decision-record.md:135` (D6 keeps triage_wait_h worktree-wide)
  - `decision-record.md:164,197` (D8 due trigger, D9 sweep age)
  - `internal/dobbyengine/config.go:118-125,190` (TriageWaitHKey, CategoryNone, minimum 1)
- Fix: name beam.triage_wait_h in D3's triage-key row, which is `operator` at every level, and in the Bound sentence.

**F-B. MEDIUM, design, `_lym/discussion/decision-record.md:100`**
- Summary: the Bound says no write of the orch raises a level. But D6 and D7 read each note's and task's level and cadence over its board chain. The orch's board writes are unrefused (Scope Out), and the D3 table has no row for moving an entry's `project`. So an orch at `halts` can upsert a note or task into a project whose `run_settings` set beam.autonomy `full` or cadence `immediate`, raising that entry's level with no config write.
- Evidence:
  - `decision-record.md:19,100-101`
  - `internal/boardengine/store.go:634` (`project` is an upsert field)
  - `pattern/PATTERN-config-layers.md` per-task chain ("from the entry through its project")
- Fix: add a D3 row "move an entry into another project or beam" with verdicts the writer picks, `operator` at least at `halts`, and name it in the Bound.

**F-C. BLOCKING, design, `_lym/discussion/decision-record.md:117`**
- Summary: D5's one markdown renderer lives in `internal/stopclass`, and D3's rows name config keys (beam.autonomy, the four triage keys, motif.discussion.interactive, loom.raddle.auto_approve). PATTERN-config-key-names requires a key named in a doc to be rendered by `configengine`'s key-name helper, but the Constraint PATTERN-leaf-packages keeps `stopclass` stdlib-only. The record's two constraints cannot both hold for the renderer as placed.
- Evidence:
  - `decision-record.md:86-87,95,117,243,251`
  - `pattern/PATTERN-leaf-packages.md:175-179`
  - PATTERN overview entry `PATTERN-config-key-names`
- Fix: have the `stopclass` renderer take each key's display name from its caller. `orchengine.RenderRoleFile` and the overview test pass names built by `configengine.KeyName` from named constants. State this in D5 and the PATTERN-leaf-packages constraint.

**F-D. MEDIUM, decision, `_lym/discussion/decision-record.md:219`**
- Summary: the parent's added entry says that at `full` the orch "promotes the resulting Sketch to raddle and releases its split, without asking". D3's row "approve a raddle split at a split perch" is `operator` at every level, and Scope Out keeps the split approval with the operator at every level. `role-autonomy.md` has the raddle proposal wait for the operator's approval. A full-level motif task therefore still stops to ask at its split, against the parent entry. Only the parent can say whether "releases its split" means approving it.
- Evidence:
  - `decision-record.md:21,84,219`
  - `contracts/orchrole/role-autonomy.md:269-274`
- Fix: the parent rules whether the orch at `full` approves a raddle split. If yes, the D3 split row's `full` cell and the Scope Out line change. If no, a `decision add` narrows the parent entry's wording to releasing the approved split's tasks.

**F-E. MEDIUM, decision, `_lym/discussion/decision-record.md:211-237`**
- Summary: the parent's entry is titled "Full makes motif tasks and projects from notes that need a Discussion". The arbiter's later entry splits the row so "make a project, or set profile `wide`" stays `operator` at `full`. The two added entries disagree on projects at `full`, and the writer cannot pick between a parent ruling and an arbiter ruling.
- Evidence: `decision-record.md:217,237`
- Fix: the parent states whether the orch at `full` makes a project, through `lym loom decision replace` folding the two entries into one.

**F-F. MEDIUM, consistency, `_lym/discussion/decision-record.md:85`**
- Summary: the body still contradicts the added entries. This overlaps the carried F12 and F13.
  - The D3 row "make a motif task or a project, or set profile `wide`" is unsplit and `operator` throughout.
  - Both Open risks bullets remain (lines 260-261).
  - The D3 acceptance criterion (line 268) lacks the motif-task and project rows.
  - The support log keeps "Letting `full` make motif tasks or projects: kept as today pending…" (`support-log.md:67`) and Q13 and Q14 as open (`support-log.md:88-89`).
- Evidence:
  - `decision-record.md:85,231,237,260-261,268`
  - `support-log.md:67,88-89`
- Fix: apply the arbiter entries' edits: split the row, drop both Open risks bullets, extend the D3 criterion, replace the Rejected alternatives line as worded, and mark Q13 and Q14 settled.

**F-G. LOW, design, `_lym/discussion/decision-record.md:189`**
- Summary: D8 decides per tick whether "a line goes", and D9 then sends one line per level among all listed notes. A fresh `immediate` note at `halts` therefore also posts a `full` line that lists only already-seen notes, waking the orch with nothing new. That contradicts D8's rationale of no wake per note in the batch case.
- Evidence: `decision-record.md:158-166,185,189`
- Fix: in D9, send a level's line only when that level holds a fresh note or a note listed due on this tick.

No throwaway repositories created.

Tool calls:
1. Grepped `internal/boardengine` for the `project` upsert field and `internal/dobbyengine/config.go` for beam.triage_wait_h's key, category and minimum. The manifest had neither the board's upsert key list nor triage_wait_h's definition.
