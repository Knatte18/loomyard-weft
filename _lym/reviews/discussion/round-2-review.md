---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "D3 now has an operator-only row for beam.autonomy and one for the four triage keys, and a Bound under the table naming what the remaining config row lets the orch set."
  - id: F2
    status: resolved
    answer: The queue-move row is operator at off, halts and full, as the parent's added entry rules.
  - id: F3
    status: resolved
    answer: "D3 defines a held verdict for the full-level accepts and gives the arbiter's budget accept a row of its own (none, lym, none)."
  - id: F4
    status: resolved
    answer: D8's trigger list holds the probe-tick due trigger, and the D8 criterion tests it.
  - id: F5
    status: resolved
    answer: "D8 carries a note whose chain did not read in both recorded sets and leaves the held set unchanged at that tick; the different wording keeps the held set's persistence, as the fixer says."
  - id: F6
    status: resolved
    answer: D8 records the notes each tick read on the board and holds only a note the last tick read and did not cover.
  - id: F7
    status: resolved
    answer: D7 posts to the dobby's own worktree's orch alone, failing while it is not live.
  - id: F8
    status: resolved
    answer: "D9's sweep takes the covered notes the dobby holds, and D7 states what happens to a held note at full and below full."
  - id: F9
    status: resolved
    answer: "D2 names the profiles module's own reinterpretation and the once-per-machine local carry beside the beam module's."
  - id: F10
    status: resolved
    answer: D6 holds beam.triage_types as one comma-separated string parsed by one lookup helper in dobbyengine.
  - id: F11
    status: resolved
    answer: "Each D3 row names its most restrictive column as its unread level: full for the held accept rows, off for every other row."
  - id: F12
    status: open
  - id: F13
    status: open
  - id: F14
    status: resolved
    answer: D6 says a listed note's module labels leave out every type label its triage_types names.
  - id: F15
    status: resolved
    answer: "D1 and the D10 halts line read \"bar a motif run's Sketch\"."
  - id: F16
    status: resolved
    answer: "D8 bounds immediate by the longer of idleCeiling and notice_probe_s, and names triageGapBound."
  - id: F17
    status: resolved
    answer: The D1, D2 criterion says the hub-wide rewrite mails once and the local carry once per machine.
  - id: F18
    status: resolved
    answer: The D1, D2 and D4 criteria each name their test's tier.
  - id: F19
    status: resolved
    answer: "D10's rationale reads \"adds two terms and widens one\"."
findings:
  - id: F20
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:72
    summary: "A clean review round past its spent budget matches both D3 accept rows: it is orch at full under \"no open BLOCKING finding and a green gate\" and held at full under \"past its spent budget\". The accept site gets two verdicts, and held narrows today's full, where circling.go refuses an accept only over an open BLOCKING finding, a red gate or an unreadable input."
    fix: "In D3, delete the row \"accept a review round past its spent budget\", so a clean round, budget spent or not, takes the row \"accept a review round with no open BLOCKING finding and a green gate\" (operator, orch, orch). Widen the row \"accept a review round over an open BLOCKING finding or a red gate\" to \"accept a review round over an open BLOCKING finding, a red gate or an input that could not be read\", which matches internal/loomcli/circling.go fullAutonomyAcceptHold. In D3's unread-level sentence, change \"`full` for the two accept rows whose `full` cell is `held`\" to \"`full` for the accept row whose `full` cell is `held`\". In the D3 acceptance criterion, change \"`full` for the two accept rows whose `full` cell is `held`\" the same way. Keep the arbiter's budget row as it stands."
  - id: F21
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:100
    summary: "D3's Bound says no write of the orch raises a level, but two board writes the table leaves to the orch do: setting a task's profile to one whose block sets beam.autonomy or a triage key, which Seed-Child writes into the pair's local layer, and moving an entry into a project whose run_settings set them, which the per-task chain reads."
    fix: "In D3's table, after the row \"make a project, or set profile `wide`\", add the row \"set an entry's profile, or move an entry into a project, whose run_settings set beam.autonomy or a triage key\" with verdicts operator, operator, operator. In the Bound paragraph under the table, after \"which only the operator sets at every level\", add \", and the row on an entry's profile and project keeps the orch from reaching those keys through a profile or a project\". In the D3 acceptance criterion, add \"profile-and-project\" to the list of rows whose verdicts are checked."
  - id: F22
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:86
    summary: "D3's config rows name beam.autonomy and the four triage keys, and D5 renders the table from one markdown renderer in internal/stopclass. PATTERN-config-key-names requires a key named in a doc to be rendered by configengine's key-name helper from named constants, but the PATTERN-leaf-packages constraint keeps stopclass on the standard library alone, so the renderer as placed breaks one of the two constraints."
    fix: "In D5, after \"from one markdown renderer in `internal/stopclass`\", add the sentence \"The renderer takes each config key's display name from its caller: `orchengine.RenderRoleFile` and the overview test pass names built by `configengine.KeyName` from named constants, so `internal/stopclass` names no key itself.\" In Constraints, in the PATTERN-leaf-packages bullet, change \"the action rows, the level names, the alias reader and the markdown renderer all fit that\" to \"the action rows, the level names, the alias reader and the markdown renderer all fit that, the renderer taking key names from its caller\"."
  - id: F23
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:42
    summary: "D2 has the rename run the way the unattended rename does, but three of those steps match a value only as text: RenameWorktreeValues and RenameRunSettingsValues type-assert a string, and CarryAutonomyFull compares to one. A worktree beam.yaml, a local file and a board entry's run_settings hold true and false as booleans, so those values would never be renamed, would then be refused, and every such place would read off."
    fix: "In D2, after the sentence \"A once-per-machine carry, behind a marker of its own as `carryAutonomyFull` has, rewrites this machine's local beam.yaml files, which are untracked.\", add: \"Every one of these steps matches `true` and `false` as YAML or JSON booleans as well as text: today's renames of the worktree file, the run_settings and the local files (`RenameWorktreeValues`, `RenameRunSettingsValues`, `CarryAutonomyFull`) match text alone, and a layer or a `run_settings` holds the old levels as booleans.\""
  - id: F24
    severity: MEDIUM
    class: consistency
    origin: handler
    carries: F12
    location: _lym/discussion/decision-record.md:260
    summary: "The added entries \"Halts keeps run-level design calls with the orch\" (parent) and \"At halts the orch keeps the run-level design calls\" (arbiter) settle the question, but Open risks still asks it, and the support log's Question ledger still lists Q13 as open."
    fix: "In decision-record.md's Open risks, delete the bullet that opens \"Question for the parent: the entry says that at `halts`\". In support-log.md's Question ledger, change Q13 to \"Q13 Does design at `halts` cover run-level design calls? Settled by the parent: no; the orch keeps `lym loom decision add` and an agent's design question at `halts`.\" D3's rows \"record a design choice with `lym loom decision add`\" and \"answer an agent's design question\" already read operator, orch, orch and stay."
  - id: F25
    severity: MEDIUM
    class: consistency
    origin: handler
    carries: F13
    location: _lym/discussion/decision-record.md:85
    summary: "The added entries \"Full makes motif tasks and projects from notes that need a Discussion\" (parent) and \"At full the orch makes a motif task from a note that needs a Discussion\" (arbiter) split D3's motif row, but the body still holds the unsplit row \"make a motif task or a project, or set profile `wide`\" as operator throughout. Open risks still asks the question, the D3 criterion lacks the new rows, and the support log keeps the old Rejected alternatives line and Q14 as open."
    fix: "In D3's table, replace the row \"make a motif task or a project, or set profile `wide`\" with two rows: \"make and release a motif task from a note that needs a Discussion\" with operator, operator, orch, and \"make a project, or set profile `wide`\" with operator, operator, operator. In Open risks, delete the bullet that opens \"Question for the parent: the entry asks that under `full`\"; Open risks then holds no bullet. In the D3 acceptance criterion's list of checked rows, add \"motif-task, project\". In support-log.md's Rejected alternatives, replace the line \"Letting `full` make motif tasks or projects: kept as today pending the parent's answer in Open risks.\" with \"Letting `full` make projects or set profile `wide`: a project spans several tasks and `wide` is a resource choice, which the entry does not hand to `full`.\" In its Question ledger, change Q14 to \"Q14 May the orch at `full` make a motif task from a note that needs a Discussion? Settled by the parent: yes; projects and profile `wide` stay the operator's.\" Before deleting the Open risks bullets, confirm the section may be left empty or with a `none` line, as the discussion spec allows; unverified, since that spec's rule on an empty Open risks section was not read."
---

### [BLOCKING] A clean round past its spent budget gets two verdicts at full

**Location:** `_lym/discussion/decision-record.md:72`

**Issue:** D3 keeps two accept rows that both cover a round with no open BLOCKING finding, a green gate and a spent budget.
At `full`, the clean-accept row says `orch` and the budget row says `held`.
That breaks D3's own rule that each verdict maps to one behaviour at a site, and D4's rule that a site only asks the table.
The `held` cell is also not today's behaviour.
`internal/loomcli/circling.go:155-166` refuses an accept at `full` only for what `fullAutonomyAcceptHold` (`:280-291`) names: an open BLOCKING finding, a red live gate, or an input that could not be read.
`contracts/orchrole/role-autonomy.md:237-242` lists the same cases.
The arbiter's own budget rule stays in its own row: `RuleBudget` closes lym's accept at every level but `true` (`internal/arbiterstop/budget.go:47`).
Round 1's F3 fix put `held` into this row, so the hunk is new this round.

### [BLOCKING] The orch can raise a task's level through its profile or its project

**Location:** `_lym/discussion/decision-record.md:100`

**Issue:** The Bound that F1's fix added promises that no write of the orch raises a level.
Two board writes break that promise, and neither has a row in the table.
The first is a profile.
A run profile's block holds `beam` settings: `dobbyengine.ReinterpretProfileAutonomyFull` rewrites beam.autonomy there (`internal/dobbyengine/reinterpret.go:194-205`).
Seed-Child writes the block into the pair's local layer, and the per-task lookup reads that layer first (`pattern/PATTERN-config-layers.md`, Per-task beam settings).
The second is a project.
A plain project's `run_settings` may hold the per-task beam keys, and an entry's chain runs through its project (same section).
So an orch at `halts` can set a task's profile, or move it into a project, that sets beam.autonomy `full` or a triage key, and change the task's level without a config write.
The table gives the operator alone only profile `wide`.
The rubric's attack-surface rule asks the bound to state what it lets through.

### [BLOCKING] The stopclass renderer cannot name the keys the rows hold

**Location:** `_lym/discussion/decision-record.md:86`

**Issue:** F1's fix added rows naming beam.autonomy and the four triage keys, beside the `setting` cells naming motif.discussion.interactive and loom.raddle.auto_approve.
D5 renders the table into the role file and the overview from one renderer in `internal/stopclass`.
PATTERN-config-key-names says that a key named in a doc is rendered in Go by `configengine`'s one key-name helper, from named constants.
The record's own Constraints keep `internal/stopclass` on the standard library alone, per PATTERN-leaf-packages (`pattern/PATTERN-leaf-packages.md`, `internal/stopclass`).
As placed, the renderer breaks one of the two.
The fix keeps both by having the caller supply the names.

### [BLOCKING] D2's rename misses the boolean values its own stores hold

**Location:** `_lym/discussion/decision-record.md:42`

**Issue:** D2, as F9's fix rewrote it, has the rename applied "the way the `unattended` rename runs today", across the hub file, worktree files, run_settings, profiles and local files.
The beam module's check accepts the old levels as YAML booleans (`internal/dobbyengine/config.go:350-352`), and that is how the toggle writes them.
Only the hub-file and profile rewrites match on node text and so see a boolean: `rewriteHubFile` and `renameProfileValues` (`reinterpret.go:226`).
The other three steps match text alone:
- `RenameWorktreeValues` asserts `values[key].(string)` (`reinterpret.go:321-323`);
- `RenameRunSettingsValues` asserts `beam[key].(string)` (`:366-367`);
- `CarryAutonomyFull` compares the value with a string (`:166-167`).

Copying the precedent's map would leave a worktree, local or run_settings `true` unrenamed.
Once D2 refuses the old names, that place reads `off`, and every hub at `true` drops to `off`.
The D1, D2 criterion would catch it at Code-Review, but the decision rests on a false claim about the precedent, and the fix is one sentence.

### [MEDIUM] F12 carried: Open risks and Q13 still ask the settled halts-design question

**Location:** `_lym/discussion/decision-record.md:260`

**Issue:** Both added entries on design calls at `halts` give `lym loom decision add` and an agent's design question to the orch, and D3 already reads so.
The parent ruled the finding in scope, but the Open risks bullet the entries tell the writer to drop is still there, and `support-log.md:88` still lists Q13 as open.
The rubric's class rules make a settled Open risks line a `consistency` finding whose fix drops the line.

### [MEDIUM] F13 carried: D3 still holds the unsplit motif row

**Location:** `_lym/discussion/decision-record.md:85`

**Issue:** The arbiter's entry spells out the edit: split the row, drop the Open risks bullet, extend the D3 criterion and replace the Rejected alternatives line.
None of it is in the body.
Line 85 still reads operator at every level, line 261 still asks the parent, and `support-log.md:67` and `:89` still hold the pre-ruling text.
The parent's entry's body names only the motif task and leaves profile `wide` to the writer, so the arbiter's split agrees with it.

## Rejected

- triage_wait_h bypasses the Bound (interactions F-A, bound-breaker 2): at `full` the orch's sweep and the darn rows already let it release those notes, and below `full` the sweep releases nothing. So a low beam.triage_wait_h leaks no permission, only timing. That is short of BLOCKING, and an incremental round raises nothing new below BLOCKING.
- A split approval at `full` contradicts the parent entry (interactions F-D, part of walkthrough W5): at `halts` and `full`, `loomengine.ApplyAutonomy` forces loom.raddle.auto_approve on, which D3's row "file a raddle proposal at Raddle-Write with no split perch" records as `lym`. A `full` motif run therefore reaches no split perch, and the parent's "releases its split, without asking" already holds.
- The two added entries disagree on projects at `full` (interactions F-E): the parent entry's decision text names only the motif task, and only its title says projects. The arbiter's later entry settles projects as the operator's, so a title alone is no ruling.
- The body contradicts the added entries (interactions F-F, walkthrough W5): merged into the F12 and F13 carries.
- A spurious per-level line (interactions F-G): LOW, and an incremental round raises nothing new below BLOCKING.
- A note unread at the first triage escapes the hold (bound-breaker 4): LOW, and one such note at worst is listed as new, which the `full` sweep would take anyway. Not raised in an incremental round.
- The `full` sweep cannot tell covered notes (walkthrough W4): a misread only shifts when a note `full` may release is taken. No permission or data is lost, so it is MEDIUM at most and not raised in an incremental round.
- The prime's local file skipped by the carry (walkthrough W3): LOW, and not raised in an incremental round.
- The boolean rename (existing-paths F-a, bound-breaker 3, walkthrough W2): deduplicated into F23.
