---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/accountpick.go#AdmitTaskStart
    summary: Any failure of the new first-session reader now refuses the task start with a backoff, a behaviour the board entry does not license, where the reservation's kind and model only tune the rating.
    fix: "In AdmitTaskStart, when firstSessionKindAndModel returns an error, do not return it. Log it with logger.Warn (message naming the task slug and the error) and call keeper.ReserveAccount(\"\", \"\"), so the start is judged as before the change. Keep the error return of keeper.ReserveAccount itself as it is. Correct the claim in docs/reference/claude-accounts.md and the AdmitTaskStart doc comment so they say an unreadable first session reserves with no kind or model. Check that internal/battencli/accountpick.go already imports internal/logger before using it, and add the import if it does not."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/battencli/accountpick.go#firstSessionKindAndModel
    summary: The reader ignores the task's run profile and run_settings, which the board entry holds and Seed-Child lays into the run's local layer, so the reserved model and the gate routing (drift.enabled, jacquard.plan.split, darn.writer, motif.discussion.model) can differ from the run's.
    fix: "In firstSessionKindAndModel, after reading task, call prepareRunSettings(configengine.Dirs{Board: fabriclayout.BoltDir(prime.HubPath)}, battenshed.RunSettings{Recipe: boardRecipe(board, task), Profile: task.Profile, Settings: task.RunSettings}) (internal/battencli/runsettings.go, same package), the same preparer Seed-Child's PrepareRunSettings wiring calls in internal/battencli/wire.go. Wrap the configreg.SettingLookup(dirs) result in a lookup that first decodes the returned document of the module (yaml.Unmarshal into map[string]any) and answers the dotted key when that document holds it, and otherwise falls back to the hub lookup. Pass the wrapped lookup to loomrecipe.FirstSessionOf and use it for the model-spec read. Under F1, a prepareRunSettings error reserves with no kind or model. Then drop the sentence \"The task's own run settings do not count, since its worktree does not exist yet.\" from docs/reference/claude-accounts.md and the matching sentence from the firstSessionKindAndModel doc comment, and say instead that the reader lays the task's run profile and run settings over the hub's settings as Seed-Child does. Add a row to TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel's board entry, or a second entry, whose run_settings set darn.writer to sonnet, and expect model sonnet."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/sessionrows.go#sessionlessStartEngines
    summary: Ahead-Check is listed as passing a run's start with no session, but it launches a check session on jacquard.plan_ahead.check_model for a task with an unlanded dependency, which dobby starts when it plans ahead, so the reservation names Plan-Write while the first launch is Ahead-Check.
    fix: "Add a parameter to loomrecipe.FirstSessionOf, dependent bool, documented as reporting whether the run's board entry depends on other entries. In the walk, when dependent is true and the row's engine is the AheadCheck engine, return FirstSession{}, false, nil. Export the AheadCheck engine name from internal/shedrecipe (for example EngineAheadCheck, renaming engineAheadCheck in registry.go and sessionrows.go) so loomrecipe can compare against it. In firstSessionKindAndModel pass len(task.DependsOn) > 0. Reword the sessionlessStartEngines comment and the shedrecipe doc paragraph so Ahead-Check is named as passing with no session only for a run with no dependency. Add a TestFirstSessionOf row: jacquard, dependent true, want none."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/accountpick.go#firstSessionKindAndModel
    summary: "An empty or non-string model-spec setting reserves the row's kind with model \"\", which matches no launch (a launch records \"default\", and darn's table refuses an empty writer), and contradicts the ReserveAccount contract that an empty kind or model leaves the rate to the account; the doc comment's \"defers to the provider's default\" is untrue for darn."
    fix: "In firstSessionKindAndModel, replace `text, _ := value.(string)` and the `if text == \"\"` branch with: `text, isString := value.(string); if !isString || text == \"\" { return \"\", \"\", nil }`. Replace the doc comment line \"The model is empty when its setting is empty, which defers to the provider's default.\" with \"Both are empty when that row's model-spec setting is empty or not a string.\""
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/accountpick.go#firstSessionKindAndModel
    summary: The undiscussed gate is answered from task.Discussed alone, but the run's seam (seedDiscussedRecord in internal/loomcli/discussionrecord.go) passes over Discussion only when the board also holds the entry's stored decision record, so a flagged entry with no stored record is reserved for Plan-Write or Raddle-Write while the run enters Discussion-Write.
    fix: "In firstSessionKindAndModel, compute discussed as task.Discussed && found, where found comes from board.DecisionRecord(slug), and pass that to loomrecipe.FirstSessionOf; a DecisionRecord error is returned like the other reads (under F1 it reserves with no kind or model). Unverified: that the run's ResolveRunID gives the task slug for a task worktree's run, so that board.DecisionRecord(slug) reads the same record the seam reads; confirm in internal/shedrun before relying on it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/accountpick.go#firstSessionKindAndModel
    summary: A writer model-spec that resolves to a Codex model (sol, astra, luna or an escape form) reserves a Claude account session of that row on a Codex model, which never runs on a Claude account.
    fix: "After registry.Resolve(spec), when resolved.Engine is not the Claude engine's name, return \"\", \"\", nil. Unverified: no exported constant for the Claude engine name was found; the builtins in internal/modelspec/registry.go spell it \"claude\". Search internal/shuttleengines and internal/shuttleengine for an existing engine-name constant and use it, or add one there under PATTERN-code-conventions rather than spelling the literal in battencli."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: internal/battencli/accountpick.go#firstSessionKindAndModel
    summary: A run whose driver kind is llm, which a hub or a task's run_settings may set through the shed driver_kind key, launches its driver session before any row and that session takes the reservation, yet the reader reserves the first row's kind and model.
    fix: "In firstSessionKindAndModel, before the walk, read the run's driver kind with childDriverKind (internal/battencli/wire.go, same package), passing the prime's config dirs and the task's recipe, and return \"\", \"\", nil when it equals shedrun.DriverLLM. Unverified: childDriverKind's exact signature and whether it reads a task's run_settings; read its definition first, and under F2 answer driver_kind from the prepared run settings too."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomengine/discussiontable.go:161
    summary: The Discussion-Write chair seat still spells shuttleengine.ModelKey{Module, discussionModelKey} inline, while the diff exported loomengine.DiscussionModel for it and switched the plan, parts and raddle seats to their vars.
    fix: "Replace `ModelKey: shuttleengine.ModelKey{Module: MotifModule, Key: discussionModelKey},` with `ModelKey: DiscussionModel,` and drop the internal/shuttleengine import from discussiontable.go if nothing else in the file uses it."
---

### [MEDIUM] A reader failure refuses the task start

**Location:** internal/battencli/accountpick.go#AdmitTaskStart

**Issue:** Before the change, `AdmitTaskStart` failed only when the reservation itself failed.
It now also fails, and `dobbyengine.admitStart` holds the task with a backoff, on any failure of `firstSessionKindAndModel`:
the board fails to open or lacks the entry,
the entry names a recipe with no embedded recipe,
a strict config load fails,
an entry gate setting is not a bool,
or a model-spec does not parse or resolve.
Such a start used to run and halt at its own row with that row's way forward, such as Seed-Child's unsupported-recipe refusal or the entry gate's `lym config` way forward.
Now the start is held at dobby with a bare error.
The board entry asks that the reservation carry the first session's kind and model, a rating input.
It does not ask that an unreadable input stop the start.
The reader's own design already reserves with no kind or model when it is unsure.
The scope lens raised the same defect as unlicensed scope; it is kept once here.

### [MEDIUM] The task's run profile and run settings are not read

**Location:** internal/battencli/accountpick.go#firstSessionKindAndModel

**Issue:** The reader resolves every setting from `fabricengine.ConfigDirs(prime)`.
Seed-Child writes the task worktree's local layer from `prepareRunSettings`, which lays the task's `run_settings` over its run profile's block for the recipe.
When the task names no profile, that is the recipe's default profile, so the profile applies to every run.
Both inputs sit on the board entry the reader already holds (`Task.Profile`, `Task.RunSettings`).
The doc's reason for leaving them out, that the worktree does not exist yet, therefore does not hold.
`darn.writer`, `motif.discussion.model`, `jacquard.plan.split` and `drift.enabled` are all keys a profile or `run_settings` may set.
A run with any of them set reserves the wrong model, or routes past the wrong rows.
The prime's anchor also stacks the prime's own worktree and local files, which no task worktree reads.

### [MEDIUM] Ahead-Check can launch the first session

**Location:** internal/shedrecipe/sessionrows.go#sessionlessStartEngines

**Issue:** The jacquard recipe's Ahead-Check row launches one check session on `jacquard.plan_ahead.check_model` for a run whose dependency is unlanded.
Dobby starts such a run when it plans ahead (`dobbyengine` `PlanAhead`, `countsAhead`).
The table classes the row as passing with no session, so the reservation names Plan-Write on the plan model while the first launch is Ahead-Check.
That is the defect this task removes, left in place for one case.
It also contradicts `StartsWithoutSession`'s own contract.
The change description's reason, that otherwise every jacquard run loses its rating, holds only for runs with no dependency, which the board entry's `DependsOn` tells apart.

### [LOW] An empty or non-string model-spec reserves a key no launch records

**Location:** internal/battencli/accountpick.go#firstSessionKindAndModel

**Issue:** With an empty setting the reservation is `{row, ""}`.
A Claude launch with no model records `default` (`unnamedModelKey`), and darn's `DarnTable` refuses an empty writer outright, so no launch matches the reserved key.
`shuttleengine.AccountKeeper.ReserveAccount` documents an empty kind or model as leaving the rate to the account's measurements, while `rateOf` rates a set kind by the kind's tally.
A value that is not a string is silently read as empty.
The affected-set lens raised the contract side; it is merged here.

### [LOW] The discussed flag alone answers the undiscussed gate

**Location:** internal/battencli/accountpick.go#firstSessionKindAndModel

**Issue:** `seedDiscussedRecord`, the run's seam, passes over the Motif block only when the board holds the entry's stored decision record.
The reader takes `task.Discussed` alone.
A flagged entry with no stored record therefore reserves the post-Discussion row while the run starts at Discussion-Write.

### [LOW] A Codex writer reserves a Claude session

**Location:** internal/battencli/accountpick.go#firstSessionKindAndModel

**Issue:** The resolved engine is never compared with the keeper's.
A writer model-spec that resolves to a Codex model reserves a Claude account session of the writer row on a Codex model, a session the Claude account never runs.

### [LOW] An llm driver's session takes the reservation

**Location:** internal/battencli/accountpick.go#firstSessionKindAndModel

**Issue:** The change description notes that an llm driver launches its session before any row and takes the reservation, and leaves it unmodelled because the template's driver kind is `go`.
`driver_kind` is a `CategoryNone` key that a hub, a profile or a task's `run_settings` may set to `llm`, and the error text in `internal/sheddriver/config.go` names those places.
The reader then reserves the first row's kind and model for a session that is the driver's.

### [NIT] The discussion seat still spells its model key inline

**Location:** internal/loomengine/discussiontable.go:161

**Issue:** `DiscussionModel` was exported for this key, and the three sibling seats now use their exported vars, but this seat keeps the inline literal.

## Rejected

- affected-set F3, the `docs/overview.md` module rows: the rows state each package's responsibility, which still holds; a new function in a package does not make its row wrong.
- The `Loosened-Check:` trailers on the seam allowlists: the seam test's header names a new genuine dependency as the list's sanctioned upkeep, each trailer names the check and the import, and loomengine, already listed, reaches `lymcwd` transitively, as configreg and shuttleengine do. No finding.
- Board entry goal G1, the wording of the reservation's removal: the repository already says the first status line call that carries activity (`docs/reference/claude-accounts.md:138`, the `recordLaunch` doc), and D10 lives in another task's record, so no change to the diff builds it. No finding.
- Merge danger: the door `two-way` holds, since the ledger's `kind` and `model` fields already existed and the launch already filled them. The blast radius `dobby` covers what the diff can break, task starts, since the registry and model-key changes are renames.
