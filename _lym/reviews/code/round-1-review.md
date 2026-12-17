---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/triageagent.go:72
    summary: "The triage agent's Go-filled write list still restates the recipe and profile rules and tells it to make a motif task of any note that needs a Discussion, against the rule set the same prompt points at."
    fix: "In triageAgentWrites, keep only the write mechanics. In the ActionTriageAgentDarn text replace \"profile `light` for a group of one note or `solid` for a bundle\" with \"the profile `lym board entry-types` gives it, where that is `light` or `solid`; a note whose profile is another is left a note and reported `waits`\", since triageProfiles in internal/boardengine/triageguard.go admits only those two. In the ActionMotifFromNote text replace the opening clause with \"A note `lym board entry-types` makes a motif task, never a `bug` or `enhancement` note with no `motif_reason` already on it, becomes a draft motif task of its own:\" and keep the rest, including the words \"recipe `motif`\", which internal/dobbyengine/triageagent_test.go asserts in the sweep prompt."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: contracts/specs/beam-triage-spec.md:1
    summary: "The shared triage instruction, the verb lym beam triage-rules and the PATTERN rule on shared job texts trace to no goal point, and the change description names them as an operator decision given by message that the record lacks."
    fix: "Leave the code in place and defer this finding to the run's parent. The choice open to the parent is a ruling that keeps the single triage instruction, its verb, the PATTERN.md line and the Shared job texts section, or a ruling that takes them out of this change. The target needs it because the decision record's Goal asks only for the entry-type rule set and for the triage texts to point at it."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/recur.go#recurringTaskFields
    summary: "A recurring bug or enhancement note on recipe motif can never file its task, even with a stated reason, because the filing drops motif_reason and the new check refuses the write."
    fix: "Add MotifReasonKey: note.MotifReason to the map of optional string fields recurringTaskFields copies, so a stated reason reaches the filed task. Add MotifReasonKey to recurGuardedFields, since it is now a field the note files, and name motif_reason in the recurringTaskFields doc comment. Hold it with one case in the existing recurring-filing test in internal/boardengine/recur_test.go: a bug note with recipe motif and a motif_reason files a task carrying that reason."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/triageguard.go#judgeTriageCreate
    summary: "The triage agent can relabel a bug or enhancement note in the same create write and so make it a motif task with no reason, and the test row MotifTaskOfAListedFeatureNote pins that bypass on a note seeded as a bug."
    fix: "In judgeTriageCreate, refuse a task of recipe shedrun.RecipeMotif with an empty MotifReason when prior or any note of removed carries LabelBug or LabelEnhancement, whatever labels the write leaves; its way forward is recipe darn, or leaving the note and reporting to the orch that it needs a Discussion. In internal/boardengine/triageguard_test.go, add a type label such as docs to the types newTriageBoard configures, seed a listed note carrying it, and let the passing motif row use that note with its labels unchanged; a feature note never reaches the listing, since operatorKeepsFeature holds it out. Turn the present relabelling of kept to feature into a refused row. Unverified: that the moved passing row still fails once motif is dropped from triageRecipes."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/motifreason.go:35
    summary: "A run's agent refused for a missing reason is told to state the reason with lym board upsert, a write the same check refuses it, and is never told to report to the orch as the goal asks."
    fix: "In the lacksMotifReason branch of checkMotifReasons, choose the way forward by runAgent. For a run's agent: give it recipe darn, or leave it a note and report to the orch that it needs a Discussion, with your reason. For any other session keep the present text. Keep the words \"give it recipe darn\" in both, which the MotifTaskOfAListedBugNote row of internal/boardengine/triageguard_test.go asserts. Name `lym board entry-types` in the run agent's motif_reason refusal above it too, so both refusals point at the rule."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/startguard.go:284
    summary: "Three start refusals, two in internal/battencli/startguard.go and one in internal/loomcli/sharedbootstrap.go, offer an upsert to recipe motif that the board now refuses for a bug or enhancement task."
    fix: "In storedRecordStartRefusal and raddleStartRefusal of internal/battencli/startguard.go and in noStoredRecordStartRefusal of internal/loomcli/sharedbootstrap.go, add after the upsert command that a bug or enhancement entry also needs \"motif_reason\":\"<reason>\" in that payload. Leave the command itself as it is, so the fragments internal/battencli/startguard_test.go and internal/battencli/startguard_integration_test.go look for still match, and update the whole-text expectations: want in TestNoStoredRecordStartRefusal of internal/loomcli/sharedbootstrap_test.go, and the raddle and stored-record texts in internal/battencli/startguard_test.go where they compare whole messages."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/specs/beam-triage-spec.md#making-a-task
    summary: "The section for every reader tells the triage agent to merge a bundle and then promote the kept note, two writes the board refuses that agent, which must make each task in one create write."
    fix: "In the Making a task section, word the first two bullets so they hold for both readers: a group becomes a task by the writes your section below gives. Move the promote, the merge followed by a promote, and the second read of the kept entry between them into The orch section. In The triage agent section, say that its one create write is `lym board upsert` of a lone note or `lym board merge` whose upsert makes the kept note the task, and that it reads the kept entry for `outsider_text` before that write. judgeTriageRemove in internal/boardengine/triageguard.go refuses a merge that makes no task, and judgeTriageCreate refuses a promote that names no profile."
  - id: F8
    severity: LOW
    class: scope
    origin: lens:code-correctness
    location: internal/boardengine/intakeguard.go#judgeIntakeAdd
    summary: "The prime's intake agent can put a motif_reason on a new note, since its name carries no slug and judgeIntakeAdd does not list the field, so a later motif promote rests on an agent's reason."
    fix: "In judgeIntakeAdd, add task.MotifReason != \"\" to the condition that refuses fields a new note may not carry, and name motif_reason in that refusal's list. Do not switch checkMotifReasons to isOperatorOrOrchSession: that would also refuse the operator's own board session, which makes tasks and is no run agent."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/motifreason.go:29
    summary: "A run's agent can clear a stated motif_reason on an entry that is not a bug or enhancement motif task, though task.go and doc.go say no run's agent changes it."
    fix: "Drop the task.MotifReason != \"\" conjunct, so the run-agent branch refuses any difference between task.MotifReason and prior.MotifReason, and word the refusal as cannot set, change or clear the reason. A new entry compares with the zero Task, so one with no reason still passes."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/shellguard/readonly.go:30
    summary: "The read-only lym allowlist admits board labels and board profiles but not the new read board entry-types, so a read-only session such as the autonomy module's answerer is refused the rule set."
    fix: "Add entry-types to the board list of lymReadOnlyAllowed, and add a passing read-only-lym row for `lym board entry-types` beside board_labels and board_profiles in internal/shellguard/rows_integration_test.go."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2557
    summary: "The overview and internal/dobbyengine/doc.go still describe the old triage rules, and the overview's board section names neither lym board entry-types nor the motif_reason refusal."
    fix: "In docs/overview.md, reword the triage agent's create writes to take recipe and profile from `lym board entry-types`, dropping the light and solid split and the motif clause for a note that needs a Discussion; in the board section, beside the `lym board profiles` line, name `lym board entry-types` and the refusal of a bug or enhancement task on motif with no motif_reason. In the triage agent section of internal/dobbyengine/doc.go, say the grouping, the notes left out and the profiles come from `lym beam triage-rules` and `lym board entry-types`, not from the prompt, and drop the restated rules."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: plugins/ly/skills/board/SKILL.md:82
    summary: "Two texts still restate parts of the rule set beside the pointer: the ly:board skill on bug and enhancement motif tasks, and the lym board profiles help on which work takes docs, research and driver."
    fix: "In SKILL.md, reduce the line to what the field is: `motif_reason` holds the stated reason the rule set asks for. In the profiles Long text of internal/boardcli/picklists.go, replace the line opening \"Darn-only: docs for documentation\" with one saying docs, research and driver are darn-only and that `lym board entry-types` says when to choose each profile."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-heddle-instructions.md:72
    summary: "The background's list of instruction carriers omits the one this diff adds to placement-rules.md, a spec under contracts/specs printed by its own verb."
    fix: "Add \"a spec under `contracts/specs` printed by its own verb\" to the carriers listed on the line that opens \"Who needs it, and when, decides its carrier\"."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/runlock.go#scopeChanged
    summary: "The doc comment of scopeChanged lists the fields it never compares and omits the new MotifReason."
    fix: "Add MotifReason to the comment's list that now reads \"Nor are RecordBodySHA256, AheadOf and Parked\"."
---

The diff builds the rule set, the verb that prints it, the stored reason and the refusal.
One text still contradicts the set: the Go-filled write list of the triage agent, whose motif tasks caused this change.
I ran tier0 of `internal/boardengine`, `internal/boardcli`, `internal/beamcli`, `internal/specverb` and `contracts/specs` through the gate: 1698 passed, 55 skipped, none failed.
I did not run the two new verbs: the installed binary lacks them, and a build of the branch would seed the live hub's specs.

### [BLOCKING] The triage agent's write list still carries its own recipe and profile rules

**Location:** `internal/dobbyengine/triageagent.go:72`

**Issue:** The prompt's `{{.writes}}` marker is filled from `triageAgentWrites`.
That text says "A note whose work needs a Discussion before any code becomes a draft motif task of its own", with no limit by type.
The rule set gives a `bug` or `enhancement` note a motif task only with a reason this agent may not state.
The darn text also sets `light` for one note and `solid` for a bundle, while the set gives `solid` to a lone note that needs more review.
The goal says the other texts "point at it, or render it in, and never restate it", and `PATTERN-stencil-ownership` as this diff words it says the same of shared job rules.
The board refuses the resulting write, so the agent is led into a refusal and an escalation.

### [MEDIUM] The single triage instruction is an unrecorded correction

**Location:** `contracts/specs/beam-triage-spec.md:1`

**Issue:** The goal asks for one entry-type set and for the triage texts to point at it.
The diff also merges the whole triage procedure into a second spec with its own verb, and adds a PATTERN rule for such texts.
`_lym/landing/summary.md` says the decision "was given by message and is not written into the change's original statement of work".
The record holds no added entry or ruling for it.

### [MEDIUM] A recurring bug note on motif can never file its task

**Location:** `internal/boardengine/recur.go#recurringTaskFields`

**Issue:** The function copies the note's labels and recipe but not its `motif_reason`.
The filed task therefore lacks a reason, `checkMotifReasons` refuses the write, and the note stays owed, so each later filing is refused too.
The refusal tells the reader to upsert the filed slug, which does not exist.

### [MEDIUM] Relabelling a note in the create write avoids the motif refusal

**Location:** `internal/boardengine/triageguard.go#judgeTriageCreate`

**Issue:** `lacksMotifReason` reads only the labels after the write, and `judgeTriageCreate` lets a create write change `labels`.
The triage agent can turn a listed `bug` note into a `feature` motif task in one write.
The row `MotifTaskOfAListedFeatureNote` does this: it writes `labels: ["feature"]` onto `kept`, which `newTriageBoard` seeds as a `bug` note.
The row's name therefore does not match what it checks.

### [MEDIUM] The refusal offers a run's agent a step the board denies it

**Location:** `internal/boardengine/motifreason.go:35`

**Issue:** A run's agent that writes a bug task on motif is told to give it recipe darn or to state the reason with `lym board upsert`.
The branch above refuses that second step for the same session.
The goal's route, a report to the orch with the reason, is missing from this message.

### [MEDIUM] Three start refusals recommend a write the board now refuses

**Location:** `internal/battencli/startguard.go:284`

**Issue:** `storedRecordStartRefusal`, `raddleStartRefusal` and `noStoredRecordStartRefusal` offer `lym board upsert` with recipe `motif` and nothing else.
For a `bug` or `enhancement` task that write now fails for want of a `motif_reason`.
The doc comment of `TestNoStoredRecordStartRefusal` says both ways forward "must run as typed", which no longer holds for those types.
The board's own refusal names the next step, which limits the harm.

### [MEDIUM] The shared section gives the triage agent writes it may not make

**Location:** `contracts/specs/beam-triage-spec.md#making-a-task`

**Issue:** The section for every reader says to fold a bundle with `lym board merge`, read the kept entry again, and then promote it.
For the triage agent a merge that makes no task is refused by `judgeTriageRemove`, and a promote that names no profile is refused by `judgeTriageCreate`.
Its own section says it "makes each task in one create write", so the instruction contradicts itself for that reader.
A refused write makes the agent hand the line to the orch.

### [LOW] The intake agent can state a motif reason

**Location:** `internal/boardengine/intakeguard.go#judgeIntakeAdd`

**Issue:** `IsRunAgentSession` needs a slug in the session's name, and the prime's intake agent has none.
`judgeIntakeAdd` lists the fields a new note may not carry and omits `motif_reason`.
The prime's triage agent is still held, since `judgeTriageCreate` refuses any field it does not list.

### [LOW] A run's agent can clear a stated reason

**Location:** `internal/boardengine/motifreason.go:29`

**Issue:** The branch skips an empty new value, so a run's agent may write `"motif_reason": ""` on a note or a darn task that holds one.
`task.go` says no run's agent "sets or changes it".

### [LOW] Read-only sessions cannot run the new verb

**Location:** `internal/shellguard/readonly.go:30`

**Issue:** `lymReadOnlyAllowed` lists the board reads one by one, and `entry-types` is not among them.
The autonomy module's answerer launches with `ReadOnly: true`, and the goal names the autonomy module as a reader.
The answerer makes no task, so the effect is small.

### [LOW] The overview and the dobby package doc describe the old rules

**Location:** `docs/overview.md:2557`

**Issue:** The overview still gives the triage agent `light` for a lone note, `solid` for a bundle, and a motif task for a note that needs a Discussion.
`internal/dobbyengine/doc.go` says the prompt itself groups notes and leaves notes out, which the triage instruction now does.
The overview's board section documents `lym board labels` and `lym board profiles` but not `lym board entry-types` or the new refusal.

### [LOW] Two texts restate the set beside its pointer

**Location:** `plugins/ly/skills/board/SKILL.md:82`

**Issue:** The skill states the motif rule for bugs and enhancements right after pointing at the verb.
The `lym board profiles` help, moved by this diff, says which work takes `docs`, `research` and `driver`, which the rule set now owns.

### [LOW] The PATTERN background omits the new carrier

**Location:** `pattern/PATTERN-heddle-instructions.md:72`

**Issue:** The line lists the carriers an instruction can have.
`placement-rules.md`, which it summarizes, gained a spec printed by its own verb, and the line did not.

### [NIT] The scope comparison's comment misses the new field

**Location:** `internal/boardengine/runlock.go#scopeChanged`

**Issue:** The comment names each field the function never compares.
`MotifReason` is now such a field and is not named.

## Rejected

- Run agents have no standing pointer at the rule set (code-scope 4): the board refuses every task such an agent would make, and it files notes only. F5 takes the useful part, naming the verb in both refusals.
- Judging the reason by `isOperatorOrOrchSession` (the fix of code-correctness 2): it would also refuse the operator's own board session. F8 keeps the finding with a narrower fix.
- A research note that waits on an open entry reaches the triage agent (part of code-affected-set F3): `orchPromotesResearch` does not read `depends_on`, so such a note stays out wherever the `research-note` row reads `orch`. F1 covers the case a cell override opens.
- A blast radius of `board` names too little: the line holds one word, and the refusal on every board write is the widest thing this change can break.
