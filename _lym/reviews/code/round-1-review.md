---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/board.go#UpsertTasksBatch
    summary: "The decision asks that a task write warn, but only UpsertTaskReporting and PromoteTo run the check; upsert-batch, merge, upsert --record-file, the web page's create, edit and promote, and raddle filing file tasks or change task bodies with no warning, and the change description's list of silent paths leaves out merge and raddle filing."
    fix: "In internal/boardengine/board.go, make UpsertTasksBatch and MergeTasks also return the steps warnings of the write, using UpsertTaskReporting's rule for each upserted entry (new, kind changed or body changed, then outsideRunStepsWarning on the stored task, read back from the store inside the write closure). In internal/boardengine/recordupsert.go, have UpsertTaskWithRecord return the same warning, compared against the entry as loaded before its store.UpsertTask call. In internal/boardcli/cli.go, put those warnings, joined with joinNotices, into a \"warning\" key in the output of upsert-batch (beside the count from outputSuccessWithCount), merge (beside outputSuccessWithTask) and the --record-file branch of upsert (line 787). Extend the help of upsert-batch and merge the way the diff extends upsert's. In internal/boardserve/write.go, applyWrite (line 134) and promote (line 164) throw away the UpsertResult and PromoteResult; carry StepsWarning back to the page in the write response. Unverified: how the page's response shows a message, since the response writer was not read. For raddle filing (internal/boardengine/raddlefile.go:172, fileRaddleEntry), return the warning of each filed task through the raddle filing's result. Unverified: which caller shows that result to whoever wrote the bodies. Add one row per newly warned verb to TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun only where the verb reaches the check through code of its own. Update the Design decisions bullet of _lym/landing/summary.md that lists the silent paths to match what is still silent."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/outsidesteps.go:98
    summary: "The patterns miss the ordinary ways a body names the other hub or the step: a hub named by its shortname or as the hub (File one task on the ts hub and start its run; Configure the hub's gate.yaml; Run lym config set gate.scoper typescript on the hub) and a hub made without a form of clone (Set up a hub called ts from the repo lym-typescript) all come back silent."
    fix: "In internal/boardengine/outsidesteps.go, widen otherHubPattern so it also matches a hub named by a word before it or after it, such as `\\bthe\\s+\\S+\\s+hub\\b` and `\\bhub\\s+(called|named)\\b`, plus the command forms `lym\\s+fabric\\s+clone` for the clone step, `lym\\s+config\\s+set` beside a hub word for the config step, and `\\b(set\\s+up|create|make)\\s+(a|the)\\s+(\\S+\\s+)?hub\\b` for the clone step. Add rows to TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun in internal/boardengine/outsidesteps_test.go for those four wordings, each with the exact steps it expects. Run the patterns over the bodies of this board's open entries before you settle them, since F3 shows a wider pattern also fires on more bodies that only describe a step."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/outsidesteps.go:147
    summary: "The warning states as fact that the body asks its run for each step, but the check only reads words; on this hub's current board every entry it matches (6 of 29 notes and tasks, among them the open task hub-language-setup-by-hand and this task's own entry) only describes a step or asks to change lym, so the warning makes a false claim about a correct body."
    fix: "In internal/boardengine/outsidesteps.go:147-149, change the warning text to say the body names the steps, not that it asks for them, for example: the body of task %q names %s, which a run's session is refused; if its run is to take those steps, the operator or the hub orch takes them before the run starts instead, so move them into those steps. Make the same change, from asks its run for to names, in the doc comments of outsideRunStepsWarning (outsidesteps.go:124-129), UpsertResult.StepsWarning (internal/boardengine/siblings.go:145-147), PromoteResult.StepsWarning (internal/boardengine/board.go:626-627), UpsertTaskReporting (siblings.go:155) and PromoteTo (board.go:628), and in the help text of upsert and promote in internal/boardcli/cli.go (lines 237 and 715). Update the want string built in TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun (internal/boardengine/outsidesteps_test.go:245-246) to the new literal text."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/outsidesteps.go:118
    summary: "The third step widens the decision's create tasks on another hub to creating tasks or starting runs on another hub, matching the word run too, and doc.go:477 states that a run's session is refused starting runs on another hub, a refusal no guard read shows."
    fix: "In internal/boardengine/outsidesteps.go, rename the third step to \"creating tasks on another hub\" and change its first pattern to `(?i)\\btasks?\\b`. Drop starting runs from the file header (outsidesteps.go:2) and from the doc comment of outsideRunStepsWarning (outsidesteps.go:126). In internal/boardengine/doc.go:477, change the first sentence of the Steps outside a run section to: A run's session is refused cloning a hub, writing hub-wide config and creating tasks on another hub. Update the expected step lists in TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun (internal/boardengine/outsidesteps_test.go:190, 200 and 205) to the new step name."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:144
    summary: "The board skill lists each case that adds a warning key to upsert and promote output and still names only the record warning, so an agent filing a task through the skill is not told what the new steps warning means."
    fix: "In plugins/ly/skills/board/SKILL.md, after the line ending \"and the write still lands.\" (line 144), add: An upsert that files a task, makes an entry a task or changes a task's body, and a promote, add a `warning` key when the body names cloning a hub, writing hub-wide config or creating tasks on another hub: a run's session is refused those steps, so move them into the steps the operator or the hub orch takes before the run starts. Keep the step names in step with F4's outcome."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/siblings.go:170
    summary: "The upsert trigger looks only at a new entry, a kind change or a body change, so an upsert that moves a task's recipe away from hardener or reopens a done task leaves an unchanged body that names a refused step with no warning, though its run will now meet the refusal."
    fix: "In internal/boardengine/siblings.go:170, change the condition to `if !existed || before.Body != task.Body || before.Kind != task.Kind || outsideRunStepsWarning(before) == \"\" {` so the warning is computed whenever the entry as loaded did not warn already: a hardener, done or note entry that becomes an open non-hardener task then warns, and an unchanged task that already warned stays silent. Update the doc comment of UpsertResult.StepsWarning (siblings.go:145) to say the warning is set when the write leaves a task that warns which did not warn before or whose body changed. Add one row to TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun with prior {kind task, recipe hardener, body allSteps} and fields {recipe darn}, expecting all three steps (or the step list F4 leaves)."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/outsidesteps.go:131
    summary: "The hardener exemption reads task.Recipe alone, so a task with no recipe of its own on a board whose board.default_recipe is hardener runs as a hardener and still gets the warning."
    fix: "In internal/boardengine/outsidesteps.go, give outsideRunStepsWarning a second parameter, recipe string, the recipe the task runs, and test `recipe == shedrun.RecipeHardener` in place of `task.Recipe == shedrun.RecipeHardener`. In UpsertTaskReporting (internal/boardengine/siblings.go:171) and PromoteTo (internal/boardengine/board.go:663), pass b.RecipeOf(task), the Board method at board.go:80 that returns the task's own recipe or board.default_recipe; with F6, also pass b.RecipeOf(before) for the before call. Update the doc comment of outsideRunStepsWarning to say a task whose run is a hardener run is exempt."
---

The diff does what the decision asks, but only partly.
`lym board upsert` and `lym board promote` now warn when a task body names cloning a hub, writing hub-wide config or creating tasks on another hub, and they name the operator or the hub orch as the one to take those steps.
No profile or guard changes, so no trial profile gains the power to build a hub.
The research preamble and its index entry are updated together and agree.
The diff touches no PATTERN file, and none is declared.

All the findings are MEDIUM or below.
Three of them are about how well the check works: other write paths stay silent (F1), the patterns miss common wordings (F2), and the warning text claims more than a word match can show (F3).

### [MEDIUM] Task writes outside upsert and promote get no warning

**Location:** `internal/boardengine/board.go#UpsertTasksBatch`, with `board.go:411` (`MergeTasks`), `internal/boardengine/recordupsert.go` (`UpsertTaskWithRecord`), `internal/boardserve/write.go:134` and `:164`, and `internal/boardengine/raddlefile.go:172`.

**Issue:** The decision covers "a task write", but the check runs only in `UpsertTaskReporting` and `PromoteTo`.
Five other paths file a task or change a task's body and never warn:
- `UpsertTasksBatch` returns only siblings, and the CLI prints only a count (`cli.go:873-877`).
- `MergeTasks` (`cli.go:1273-1277`) can upsert a new task.
- `upsert --record-file` goes through `UpsertTaskWithRecord` (`cli.go:787`).
- The web page calls the two warning methods but throws away their results.
- Raddle filing calls `store.UpsertTask` directly.

The change description names three of these as deliberate.
It does not name `merge` or raddle filing.
The record has no ruling that narrows the scope.

### [MEDIUM] The patterns miss a hub named by its shortname or as "the hub"

**Location:** `internal/boardengine/outsidesteps.go:98`

**Issue:** The config step and the other-hub step fire only on "hub-wide" or on "hub" after one of seven qualifiers, and the clone step needs a form of "clone".
I ran the patterns over sample sentences.
"File one task on the ts hub and start its run", "Configure the hub's gate.yaml", "Run lym config set gate.scoper typescript on the hub" and "Set up a hub called ts from the repo lym-typescript" all come back silent.
These are the most likely ways a task body would ask for the trial's three steps.

### [MEDIUM] The warning claims the body asks for steps it may only describe

**Location:** `internal/boardengine/outsidesteps.go:147`

**Issue:** I ran the shipped patterns over every note and task body on this hub's board (`_bolt/board.json`).
6 of 29 entries match, and none of them asks a run to take a step:
- `hub-language-setup-by-hand`, an open darn task, asks to change what `lym fabric clone` leaves behind.
- This task's own entry describes the incident.
- Four notes describe farm, tenter and area behaviour.

The package doc admits that a describing body can warn.
But the warning text says "asks its run for … which a run's session is refused", which is false for all six.
An operator who trusts it would rewrite a correct body.

### [LOW] "Starting runs on another hub" goes beyond the decision and names an unverified refusal

**Location:** `internal/boardengine/outsidesteps.go:118`

**Issue:** The decision lists three steps: clone a hub, write hub-wide config, create tasks on another hub.
The code adds starting runs and matches the bare word "run", which also catches sentences such as "A task's run on a new hub shows Go-only output".
`doc.go:477` says a run's session is refused starting runs on another hub.
I found no guard that refuses it: `adoptcli` has no session refusal, and the only adopt row in the shell guard covers `--take-hold`.
The refusal that does exist is `checkTaskCreation`, which stops a run session creating a task on any hub.

### [LOW] The board skill does not describe the new warning

**Location:** `plugins/ly/skills/board/SKILL.md:144`

**Issue:** Lines 140-144 list the cases that add a `warning` key to upsert and promote output, and the steps warning is not among them.
The warning text explains itself, so this is LOW.

### [LOW] A recipe change or a reopen exposes a step body without a warning

**Location:** `internal/boardengine/siblings.go:170`

**Issue:** The condition reads only a new entry, a kind change and a body change.
If an upsert moves a task's recipe from hardener to darn, or reopens a done task, the body is unchanged and names a refused step, but the write stays silent.
The run will still meet the refusal.

### [LOW] The hardener exemption ignores board.default_recipe

**Location:** `internal/boardengine/outsidesteps.go:131`

**Issue:** `task.Recipe` is empty for a task that runs the board's default recipe, but `Board.RecipeOf` resolves it.
A hub whose default recipe is hardener would therefore get the warning on its hardener tasks.

## Focus notes

- Write paths (entry 1): settled under F1.
  Front tasks (`FileFrontTask`) and issue intake write bodies lym generates, not bodies a person writes, so they are left out of F1.
- Trigger conditions (entry 2): a promote that changes nothing returns no warning.
  A promote that sets `--recipe hardener` is exempt.
  Both are correct.
  A recipe change and a reopen are F6.
- Patterns (entry 3): F2 covers the misses and F3 the false warnings.
  The trial's own wording ("clone a sandbox hub, configure it and start one run there") warns of all three steps, as the test pins.
- Refusal claims (entry 4): `internal/fabriccli/roleguard.go` refuses the mutating fabric verbs to a sandboxed role, except under its own `.lym/harden-sandbox`.
  `internal/configcli/hubwide.go:69` refuses a hub-wide write from a task session, and its way forward names "the operator or the hub orch", matching the warning.
  `internal/boardengine/taskguard.go` refuses a run session's new task on any hub.
  I found no refusal of starting runs (F4).
  The doc justifies the hardener exemption only by cloning, and I did not check whether config writes and task creation are allowed inside a sandbox hub.
- Wording (entry 5): the help text, the doc.go section and the doc comments match the code.
  The board skill is F5, and F3's rewording runs through all of them.
- Tests (entry 6): the one tier0 table test covers upsert and promote, and each row checks what its name says.
  The expected text comes from a literal format string, not from the code under test.
  The CLI join is a single `joinNotices` call, and a missing test for it is no finding.
