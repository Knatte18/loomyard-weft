---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:79
    summary: "D3's row \"set a per-worktree config key or a task's run_settings\" gives the orch this alone at halts with no stated bound, so an orch at halts can set beam.autonomy to full on its worktree or a task and take every full cell, and can flip the triage keys"
    fix: "In D3, split the row: add a row \"set beam.autonomy, in a worktree's beam.yaml or a task's run_settings\" with operator at off, halts and full, and name the four triage keys of D6 in the same operator row or in a row of their own with the verdicts the writer picks. Then add a Bound line under D3 stating what the remaining config row lets the orch change alone (every other per-worktree key and run_settings key) and that no orch write raises a level. Extend the D3 acceptance criterion to check the new row's verdicts."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:73
    summary: "D3's row \"move a task in the start queue\" gives the orch at full a permission it lacks today (contracts/orchrole/orch-role.md:42 allows a queue move only on the operator's word), contradicting D3's rationale that only the triage cadence changes what a level allows, and states no bound"
    fix: "In D3, set the queue-move row to operator at off, halts and full, as orch-role.md:42 has it today. If the writer keeps orch at full instead, add a Bound line to D3 naming which tasks it may move (those whose parent_beam is the orch's own worktree) and what it may not skip, and change D3's rationale sentence \"what a level allows changes only by the triage cadence of D6 to D9\" to name this change too."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:55
    summary: "D3's verdicts cannot drive the accept sites as D4 requires: the operator cell means \"the operator may run the accept\" at off but \"refused\" at full (circling.go:155 refuses only at full), and arbiterstop.RuleBudget, lym's arbiter and not the orch, must read the orch cell at halts as its own permission, so a site that only asks the table must still compare levels"
    fix: "In D3, define the verdicts so each maps to one Go behaviour at every site: add a verdict for the full-level hold (for example `held`: no one accepts, the orch holds the run) and use it in place of operator at full in the rows \"accept a review round over an open BLOCKING finding or a red gate\" and \"accept a review round past its spent budget\"; and give the arbiter's budget accept a row of its own, verdict lym at halts and none at off and full, so RuleBudget asks that row. Update the sentence \"An operator cell at full is no ask\" and the D3 and D4 acceptance criteria to match."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:141
    summary: "D8's closed trigger list has no due trigger, so a note listed as new and still a note at beam.triage_wait_h sends no line until another fresh note triggers one; today a probe tick posts for a due note alone (triage.go:198-199), and the full sweep relies on it"
    fix: "In D8's trigger list, add the bullet \"on a probe tick, a listed note outside the held set has waited its dobby's beam.triage_wait_h since its creation and no line listed it due\", and add a row for it to the D8 acceptance criterion's broad test."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:150
    summary: "D8 records per tick only the notes covered at it and drops today's carry of a note whose chain did not read (recordedBugNotes, triage.go:61-74), so one failed chain read makes the third held rule hold that note for good"
    fix: "In D8, after \"Each recorded tick keeps the set of notes that were covered at it\", add: a note whose chain did not read at the tick is recorded as covered when the last recorded tick recorded it, and a note whose chain did not read is neither listed nor held at that tick. Add a row for a one-tick chain-read failure to the D8 broad test."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:155
    summary: "D8's third held rule holds a note created before the last recorded tick started and not covered at it, so a note filed on another machine that reaches this dobby's board only after a fetch is held forever; D7 spreads today's prime-only flaw to every beam"
    fix: "In D8, key the third held rule on the board, not on creation time: hold a note not covered at the last recorded tick only when the last tick read it on the board and it was then not covered (record the slugs the tick read, covered or not, beside the covered set); a note the last tick did not read at all is fresh. Add a row for a note first read after a later-dated tick to the D8 broad test."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:131
    summary: "D7 says a beam's dobby posts to its own worktree's orch, but the existing post seam walks to the nearest live orch (orchcli.NotifyFromScoped, intake.go:44), so with the beam's orch down a beam's line lands on an ancestor orch that may not write that board, the case D7's rationale rules out"
    fix: "In D7, state that the triage post goes to the dobby's own worktree's orch alone, fails while that orch is not live, and leaves the notes fresh for a later tick; add a row for a down beam orch to the D6, D7 acceptance test."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:172
    summary: "Held covered notes have no owner: D9 says Releasing every other note takes only the notes triage does not cover, so D7's claim that at full the orch's sweep takes held notes is false, and below full held notes (every one at the upgrade and at a beam's first triage) never reach a proposal line"
    fix: "In D9, change \"Releasing every other note takes the notes triage does not cover\" to \"Releasing every other note takes the notes triage does not cover and the covered notes the dobby holds\"; in D7, replace \"at full the orch's own sweep of the board still takes them\" with a statement of what happens at each level, and either accept below full that held notes wait for the operator, saying so, or have the first triage after the upgrade and a beam's first triage list held notes once in a line stamped with their level."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:43
    summary: "D2's walk omits the precedent's two other stores: the per-machine carry of machine-local beam.yaml files (carryAutonomyFull, hubreconcile/reinterpret.go:137-147) and a reinterpretation of its own on the profiles module (configreg.go:181), so a local or profile true is refused after the rename and reads as off"
    fix: "In D2, replace \"A configreg.Reinterpretation on the beam module ... in run profiles' run_settings\" with: one Reinterpretation on the beam module for the hub base file, walked worktrees' beam.yaml and board run_settings; one on the profiles module for run profiles' run_settings; and a once-per-machine carry of this machine's local beam.yaml files behind its own marker, as carryAutonomyFull does. Add a machine-local beam.yaml holding true to the D1, D2 acceptance criterion."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:116
    summary: "beam.triage_types is a list, but D6's rationale says scalar keys fit the per-task lookup, which returns one string (dobbyengine.LookupWithSource), and the record names no list read or run_settings encoding for it"
    fix: "In D6, state how triage_types is held and read: either a comma-separated scalar string (for example `bug,enhancement`) parsed by one lookup helper in dobbyengine, or a YAML list the per-task lookup gains a list read for, naming which, and correct the rationale's \"separate scalar keys\" to match."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:56
    summary: "D3's unread level of full for the accept rows fails open for the row \"accept a review round with no open BLOCKING finding and a green gate\", which is orch at full, so an unread level hands that accept to the orch alone; today's fail-closed reader bounds only the BLOCKING and red-gate accepts"
    fix: "In D3, state the unread level per row as its most restrictive column: off for the clean-accept row and for every row whose off cell is operator, full for the rows \"accept a review round over an open BLOCKING finding or a red gate\" and \"past its spent budget\"; update the D3 acceptance criterion to check each row's unread level."
  - id: F12
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:205
    summary: "Open risk for the parent: the entry says that at halts \"the operator still decides releases and design\"; D3 gives the orch at halts the run-level design calls (lym loom decision add, an agent's design question) as true does today"
    fix: "The parent rules whether design at halts covers run-level design calls. If it does, the D3 rows \"record a design choice with lym loom decision add\" and \"answer an agent's design question\" become operator at halts; if not, the record keeps them orch and drops the Open risks line."
  - id: F13
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:206
    summary: "Open risk for the parent: the entry asks that at full the orch builds every buildable note itself, never stopping to ask; D3 keeps a note that needs a Discussion, and so a motif task and a project, the operator's at full"
    fix: "The parent rules whether the orch at full makes a motif task from a note that needs a Discussion. If yes, the D3 row \"make a motif task or a project, or set profile wide\" splits and its motif-task cell becomes orch at full; if no, the record keeps it and drops the Open risks line and the matching Rejected alternatives line."
  - id: F14
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:116
    summary: "The note reader strips only the bug label from a note's module labels (beamcli/dobbyintake.go bugNotes), so under triage_types [bug, enhancement] the enhancement label is listed as a module label and the orch groups by it"
    fix: "In D6 or D9, state that a listed note's module labels leave out every type label its triage_types names."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:30
    summary: "D1 and the D10 halts line say the operator still makes and releases tasks from notes at halts, but D3 gives the orch at halts the promotion of a motif run's Sketch, a note, to its raddle run"
    fix: "In D1 and in D10's halts glossary line, change \"makes and releases tasks from notes\" to \"makes and releases tasks from notes, bar a motif run's Sketch\"."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:159
    summary: "D8's bound for immediate, at most the dobby's idle ceiling after filing, fails while a run is in flight with notice_probe_s above 60 seconds, since the loop then waits the probe interval; the code's own figure is the longer of idleCeiling and the probe interval (triageGapBound)"
    fix: "In D8, change \"at most its idle ceiling after the note is filed\" to \"at most the longer of the dobby's idle ceiling (dobbyengine's idleCeiling) and its probe interval (batten's notice_probe_s) after the note reaches its board\", and name the gap bound as dobbyengine's triageGapBound where D8 first uses it."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:210
    summary: "The D1, D2 criterion says the walk mails the prime orch once, but the precedent D2 follows mails from the hub-wide reinterpretation and again from the once-per-machine local carry"
    fix: "In the D1, D2 acceptance criterion, replace \"the walk mails the prime orch once\" with \"the hub-wide rewrite mails the prime orch once and the local carry once per machine\", matching whatever F9's fix settles."
  - id: F18
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:211
    summary: "Three acceptance criteria name no test tier: the D1 toggle and view check, the D2 refusal of a layer or run_settings holding true, and the D4 accept checks, each left to \"existing tests may meet this\" or untiered"
    fix: "In the D1, D2 and D4 acceptance criteria, name each check's test intent and tier: the toggle and view at the tier of the existing beamcli and hubgeom tests, the layer refusal at tier0 in configengine or beamsetting, and the D4 accept checks at the tier of the existing loomcli circling and arbiterstop tests."
  - id: F19
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:184
    summary: "D10's rationale says the design adds one term and widens one, but D10 adds two lines (halts, triage cadence) and widens one (settlement table)"
    fix: "In D10's rationale, change \"adds one term and widens one\" to \"adds two terms and widens one\"."
---

### [BLOCKING] Config row lets the orch at halts raise its own level

**Location:** `_lym/discussion/decision-record.md:79`
**Issue:** beam.autonomy is a per-worktree key and a `run_settings` key, so the row "set a per-worktree config key or a task's `run_settings`" at `halts` lets the orch set itself or a task to `full`. That turns every `operator` cell at `halts` into one the orch can bypass. The rubric's attack-surface rule asks the Decision to state what such an edge lets through and what bounds it, and D3 states neither. The triage keys of D6 sit in the same row. Raised by bound-breaker and by the handler.

### [BLOCKING] Queue move at full is a new permission with no bound

**Location:** `_lym/discussion/decision-record.md:73`
**Issue:** `contracts/orchrole/orch-role.md:42` lets the orch move a task with `lym board queue` "only on the operator's word", and `role-autonomy.md` makes no exception for it. D3 gives the orch this move alone at `full`, yet its rationale says the verdicts restate today's behaviour. The row is a new orch-alone edge with no stated bound. Raised by bound-breaker and by the handler.

### [BLOCKING] The verdicts cannot drive the accept sites without a level compare

**Location:** `_lym/discussion/decision-record.md:55`
**Issue:** The circling verb gets `operator` at both `off` and `full`. Today it accepts at `off`, on the operator's word, and refuses at `full` (`internal/loomcli/circling.go:155`); the D4 criterion keeps both behaviours. The verb cannot tell who calls it, so it cannot get both from one verdict without comparing the level, which D4 forbids. `arbiterstop.RuleBudget` (`internal/arbiterstop/budget.go:47`) is lym's arbiter, not the orch. Under D4 it would have to read the `orch` cell at `halts` as its own permission, against D3's definition of `orch`. Walkthrough (finding 1) and interactions (F3) found the same defect.

### [MEDIUM] A note coming due sends no line

**Location:** `_lym/discussion/decision-record.md:141`
**Issue:** Every D8 trigger needs a fresh note. A note listed as new leaves the fresh set, so when it comes due nothing posts until another note arrives. Today's `postTriage` posts for a due note on a probe tick (`internal/dobbyengine/triage.go:198-199`), and "keeps today's rule" covers only the marking. Interactions, walkthrough and the handler all found it.

### [MEDIUM] A failed chain read holds a note for good

**Location:** `_lym/discussion/decision-record.md:150`
**Issue:** `recordedBugNotes` (`internal/dobbyengine/triage.go:61-74`) carries a note whose level did not read when the last tick held it. D8's covered set drops that carry. One failed read of any of the five per-task keys therefore leaves the note uncovered at that tick, and the third held rule holds it from then on. Interactions, existing-paths and bound-breaker all found it.

### [MEDIUM] A note fetched after a later-dated tick is held forever

**Location:** `_lym/discussion/decision-record.md:155`
**Issue:** The third held rule keys on creation time against the last tick's start. A note filed on another machine can carry a `Created` earlier than a tick that ran before the fetch brought it in. That tick never covered it, so it is held. Today's `chainBelow` (`triage.go:161`) has this flaw at the prime alone; D7 spreads it to every beam, and under `immediate` such a note never reaches the orch.

### [MEDIUM] A beam's triage line can reach another beam's orch

**Location:** `_lym/discussion/decision-record.md:131`
**Issue:** `IntakeDeps.Post` sends to the nearest live orch (`internal/dobbyengine/intake.go:44`), and the wiring walks up through `orchcli.NotifyFromScoped`. Reused for a beam whose orch is down, it hands the beam's notes to an ancestor orch, which D7's rationale rules out. D7 does not say the new post stays with its own orch and retries. Existing-paths, walkthrough and bound-breaker all found it.

### [MEDIUM] Held covered notes have no owner

**Location:** `_lym/discussion/decision-record.md:172`
**Issue:** D9 limits Releasing every other note to notes triage does not cover, so a held covered note is never listed and never swept. D7's claim that the `full` sweep takes notes held at a beam's first triage is then false. Below `full`, every note held at the upgrade and at a beam's first triage never reaches a proposal line. Today's role text lets the sweep take a bug note past `beam.triage_wait_h` (`role-autonomy.md:182-185`), and D9 drops that rule. Found by the handler; bound-breaker (finding 7) found the below-`full` half.

### [MEDIUM] The rename migration misses the machine-local files and the profiles module

**Location:** `_lym/discussion/decision-record.md:43`
**Issue:** The `unattended` precedent has a once-per-machine carry of local beam.yaml files (`internal/hubreconcile/reinterpret.go:137-147`) and a reinterpretation of its own on the profiles module (`internal/configreg/configreg.go:181`). D2 names one reinterpretation on the beam module, applied to profiles too, and no local carry. After the rename a local `true` is refused, and a failed read reads `off` (`internal/hubgeom/autonomy.go:27-30`).

### [MEDIUM] triage_types is a list, but the per-task lookup reads one string

**Location:** `_lym/discussion/decision-record.md:116`
**Issue:** `dobbyengine.LookupWithSource` returns one string per key. D6's rationale calls the keys scalar, yet `triage_types` is a list, and the record names neither its encoding in `run_settings` nor how the lookup reads it.

### [MEDIUM] An unread level fails open for the clean accept

**Location:** `_lym/discussion/decision-record.md:56`
**Issue:** The clean-accept row is `operator` at `off` and `orch` at `full`, so reading an unread level as `full` gives that accept to the orch alone. The record says it "fails closed as the Bouncer's bound does", which is false for this row.

### [MEDIUM] Parent question: does design at halts cover run-level design calls

**Location:** `_lym/discussion/decision-record.md:205`
**Issue:** The entry says that at `halts` "the operator still decides releases and design". D3 gives the orch the run-level design calls at `halts`. Only the parent can settle what the entry meant.

### [MEDIUM] Parent question: may full make a motif task from a note

**Location:** `_lym/discussion/decision-record.md:206`
**Issue:** The entry asks that at `full` the orch "builds every buildable note itself, never stopping to ask". D3 keeps motif tasks and projects the operator's at `full`. Only the parent can settle whether such a note counts as buildable.

### [LOW] Type labels leak into module labels

**Location:** `_lym/discussion/decision-record.md:116`
**Issue:** `bugNotes` in `internal/beamcli/dobbyintake.go` strips only the `bug` label. A wider triage_types would list `enhancement` as a module label, and the orch groups notes by module label.

### [LOW] halts wording clashes with the Sketch promotion row

**Location:** `_lym/discussion/decision-record.md:30`
**Issue:** D1 and D10 say the operator still makes tasks from notes at `halts`, while D3 gives the orch the Sketch's promotion at `halts`.

### [LOW] The immediate bound misstates the tick wait

**Location:** `_lym/discussion/decision-record.md:159`
**Issue:** While a run is in flight the loop waits the probe interval, which `notice_probe_s` can set above the one-minute `idleCeiling` (`internal/dobbyengine/loop.go:983-991`). The record also names the gap bound and the idle ceiling only in prose; they are `triageGapBound` (`internal/dobbyengine/triage.go:21-26`) and `idleCeiling` (`internal/dobbyengine/loop.go:28-29`).

### [LOW] Mail count in the migration criterion

**Location:** `_lym/discussion/decision-record.md:210`
**Issue:** The precedent's walk mails twice, once from the hub-wide rewrite and once from the local carry, but the criterion says once.

### [LOW] Untiered acceptance checks

**Location:** `_lym/discussion/decision-record.md:211`
**Issue:** The D1 toggle and view check, the D2 layer refusal and the D4 accept checks name no tier, which the rubric's "check left for the reviewer to infer" rule asks for.

### [NIT] D10 rationale miscounts

**Location:** `_lym/discussion/decision-record.md:184`
**Issue:** D10 adds two glossary terms and widens one, but its rationale says it adds one term and widens one.

## Rejected

- Walkthrough finding 4 (LOW, D7 post route) is merged into F7, which bound-breaker and existing-paths raised at MEDIUM.
- Interactions F3 (budget row read by the arbiter) is merged into F3 as the same verdict-to-site defect.
- Bound-breaker finding 7 (held notes below full) is merged into F8.
- Leanness, focus 5: no relocation is raised. The D3 table is the decision itself, not a restatement. The rationale lines are one sentence each. Auto-mode assumptions lists picks, which Open risks does not repeat. The support log carries no requirement the plan writer would lose: its Interview and ledger restate decisions the record already holds.
- Board scope, focus 6: no Decision edits the task's own entry, files or promotes a task, or writes a hub-wide module. `beam` is not on `lym config --help`'s hub-wide list, and D6 names the operator or the hub orch for loomyard's triage_types.
- Focus 2, `beam.triage_wait_h`'s due rule: the code fixes the value (`internal/dobbyengine/config.go:118-125`), and D6 says which worktree's value each reader takes. No research is deferred. The gap bound and idle ceiling naming is F16.
- Focus 4, test shape: the D8 and D9 criteria share one broad test, and none asks for a test per case. The D6, D7 test and the D8 broad test sit at one tier and could be one test, but the criteria do not forbid that, so no finding is raised.
