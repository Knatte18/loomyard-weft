---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/stopclass/actions.go#ActionSetCapacity
    summary: The new capacity row reads operator at halts for beam.max_runs and beam.gate_host, per-worktree and per-task keys the unchanged set-other-key row gives the orch at halts, so the diff narrows halts unasked and leaves two rows disagreeing on one key.
    fix: "In internal/stopclass/actions.go, in the ActionSetCapacity row, change `halts: VerdictOperator` to `halts: VerdictOrch`, and change its text to \"set a capacity key, such as %s or %s\" (drop \"or a gate tier's farm\"), so a hub-wide farm key stays under ActionSetHubWideKey (operator at halts). In internal/stopclass/stopclass_test.go change the ActionSetCapacity row of TestDecide_ActionRows to `{stopclass.ActionSetCapacity, operator, orch, orch, operator}`. Re-render the block between the lym:autonomy-table markers in docs/overview.md to the new row text and cells. Unverified: whether a gate tier's farm is a hub-wide key; the fix holds either way, since ActionSetHubWideKey or ActionSetOtherKey covers it."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/stopclass/actions.go#ActionProfileOrProject
    summary: Giving an entry a profile or project whose chain sets a triage key stays operator at full, while setting those same triage keys directly is now orch, reports at full; only the beam.autonomy half of the row has a ground.
    fix: "In internal/stopclass/actions.go, narrow the ActionProfileOrProject row's text and keys to beam.autonomy alone (keys: []SettingKey{KeyAutonomy}; text naming only %s), keeping operator in every column. Add a row, ActionProfileTriageKeys, right after it in actionOrder: text \"give an entry, when making it or later, a profile or a project, or take it out of a project, whose block or project chain sets %s, %s, %s or %s\", keys KeyTriageCadence, KeyTriageTypes, KeyTriageBatchMin, KeyTriageBatchCount, off VerdictOperator, halts VerdictOperator, full VerdictOrch, reports true, unread LevelOff. Add its row `{stopclass.ActionProfileTriageKeys, operator, operator, orch, operator}` to TestDecide_ActionRows and pin the narrowed ActionProfileOrProject row there unchanged. Re-render the overview's autonomy-table block."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/cli.go:531
    summary: "The `lym board queue` help and the MoveInQueue refusal still say \"only the operator, or the orch on the operator's word, orders the queue\" with no level, against the queue-move cell orch, reports at full."
    fix: "In internal/boardcli/cli.go:531 replace \"only the operator, or the orch on the operator's word, orders the queue.\" with \"only the operator orders the queue, or the orch: on the operator's word, or where the autonomy table gives it the move.\" In internal/boardengine/queue.go:129 change the refusal's \"only the operator, or the orch on the operator's word, orders the queue\" to the same wording. Update any test asserting the old refusal text to the new one."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: internal/beamcli/autonomytable.go:47
    summary: "The help of `lym beam autonomy` and the change description say it runs from a task worktree, but runVerb calls battencli.ResolveBattenPrime, which refuses any worktree that is neither the prime nor a beam (internal/battencli/refusal.go:57-62)."
    fix: "In internal/beamcli/autonomytable.go:47 replace \"It runs from the prime, a beam or a task worktree.\" with \"It runs from the prime or a beam.\" In _lym/landing/summary.md replace \"It runs from the prime, a beam or a task worktree.\" with \"It runs from the prime or a beam.\""
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/orch-role.md:242
    summary: The rule keeping taken-over runs paused now covers only an adopt the operator decided, so at full an adopt the orch decides itself carries no rule for the runs it took over, the safeguard the focus names.
    fix: "In contracts/orchrole/orch-role.md:242 replace \"After an adopt the operator decided, keep the runs it took over paused until the operator says go.\" with \"After an adopt, keep the runs it took over paused until the operator says go; at `full`, after an adopt you decided, keep them paused until the adopt's check is green, then resume each as the autonomy table's resume row gives you and report it.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-triage.md:6
    summary: "The module's triage instruction says \"A note that needs a project or profile `wide` stays a note.\", which contradicts the project-or-wide cell, now orch, reports at full, the only level the module sends that mail."
    fix: "In contracts/stencils/autonomy/autonomy-kind-triage.md:6 replace \"A note that needs a project or profile `wide` stays a note.\" with \"A note that needs a project or profile `wide` becomes a draft project, made with `lym board upsert` and `\\\"kind\\\":\\\"project\\\"`; report it to the operator.\" Unverified: whether a stencil test pins that line; update it if one does."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:239
    summary: "\"Only the operator decides what becomes a task.\" names no level and contradicts the orch's triage row at full."
    fix: "In plugins/ly/skills/board/SKILL.md:239 replace \"Only the operator decides what becomes a task.\" with \"Only the operator decides what becomes a task, or the orch where `lym beam autonomy`'s table gives it the call.\""
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/glossary.md:16
    summary: "The intake agent entry says it opens by `lym board intake start` on the operator's word, with no level, against the orch's intake row at full."
    fix: "In internal/heddleengine/glossary.md:16 replace \"or by `lym board intake start` on the operator's word\" with \"or by `lym board intake start`, which the orch runs on the operator's word or where the autonomy table gives it the start\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchengine/doc.go:49
    summary: "The package doc still says the role carries no level text and that the module's mail alone carries what a level asks, while the role now names off and halts in its rules and points at `lym beam autonomy`."
    fix: "In internal/orchengine/doc.go:49-50 replace \"the role carries no level text,\\n// and the autonomy module's mail to the orch carries the instruction a level asks for.\" with \"the role carries no level's answer;\\n// the orch reads its level and the table through `lym beam autonomy`, and the autonomy module's mail carries the instruction a level asks for.\""
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:983
    summary: "The overview's beam module entry lists every beam verb, the hidden ones included, but omits the new `lym beam autonomy`."
    fix: "In docs/overview.md:983, before \"and the hidden `lym beam dobby`\", insert \"`lym beam autonomy`, which prints the worktree's `beam.autonomy` level beside the settlement table's action rows, from the prime and from any beam, \"."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/stopclass/actions.go#ActionAdopt
    summary: "The adopt row gives the orch `lym adopt` at full without saying that `--take-hold`, the only way in while another machine holds the hub, stays the operator's (internal/shellguard/rows.go:380, docs/overview.md:980)."
    fix: "In internal/stopclass/actions.go change the ActionAdopt row text to \"take runs over from another machine with `lym adopt`, never `--take-hold`\" and its constant's doc comment to match; re-render the overview's autonomy-table block."
  - id: F12
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/stopclass/actions.go#ActionAcceptHeld
    summary: "The accept-over-a-BLOCKING-finding row stays held at full, so a knock-off reaches the operator, while the operator's decision says the orch decides every cell at full; the diff neither changes the cell nor states why it stays."
    fix: "Defer to the run's parent, who chooses: keep held at full as a safeguard, and add to docs/overview.md's Autonomy section a sentence saying a held cell at full holds the run for a knock-off by design; or change the row's full cell to VerdictOrch with reports, update TestDecide_ActionRows and re-render the overview's block."
---

### [MEDIUM] Capacity row narrows halts and overlaps the per-worktree key row

**Location:** internal/stopclass/actions.go#ActionSetCapacity
**Issue:** `beam.max_runs` and `beam.gate_host` are per-worktree and per-task beam keys (internal/beamsetting/beamsetting.go:3).
Before the diff, "set any other per-worktree config key or `run_settings` key" covered them, `orch` at `halts`.
The new capacity row reads `operator` at `halts`, a narrowing the decision record does not ask for, since it widens only `full`.
The two rows now give different `halts` answers for the same key.

### [MEDIUM] Profile-or-project row keeps triage keys the operator's at full

**Location:** internal/stopclass/actions.go#ActionProfileOrProject
**Issue:** The diff makes setting the triage keys directly `orch, reports` at `full`, but giving an entry a profile or project that sets the same keys stays `operator` at every level.
The operator decision holds back only `beam.autonomy`, and the change description cites only that half.

### [MEDIUM] Queue verb help and refusal stay unlevelled

**Location:** internal/boardcli/cli.go:531
**Issue:** The diff levelled the queue rule in `internal/boardengine/doc.go` and the `ly:board` skill, but not in the help the orch reads or in the refusal at internal/boardengine/queue.go:129.
Both still say the orch orders the queue only on the operator's word, against the `full` cell.

### [MEDIUM] `lym beam autonomy` claims to run from a task worktree

**Location:** internal/beamcli/autonomytable.go:47
**Issue:** `runVerb` resolves through `battencli.ResolveBattenPrime`, which refuses a worktree that is neither the prime nor a beam (internal/battencli/refusal.go:57-62).
The help and the change description both claim the verb runs from a task worktree.

### [MEDIUM] No rule for runs an orch-decided adopt takes over

**Location:** contracts/orchrole/orch-role.md:242
**Issue:** The diff narrowed "After an adopt, keep the runs it took over paused until the operator says go" to an adopt the operator decided.
At `full` the orch decides the adopt itself, and the role then says nothing about the runs it took over: when they resume, and on what.
That bound was the safeguard on the takeover, and nothing replaces it.

### [LOW] Module's triage instruction keeps project-worthy notes as notes

**Location:** contracts/stencils/autonomy/autonomy-kind-triage.md:6
**Issue:** The module sends triage mail only at `full`, and the orch acts on its instruction.
The instruction keeps a note that needs a project as a note, so the widened project-or-wide cell never takes effect in triage.

### [LOW] Board skill's run-session section states an unlevelled operator rule

**Location:** plugins/ly/skills/board/SKILL.md:239
**Issue:** "Only the operator decides what becomes a task." follows the line that exempts the orch roles, and names no level.

### [LOW] Glossary's intake entry is unlevelled

**Location:** internal/heddleengine/glossary.md:16
**Issue:** The shipped glossary says the intake start runs on the operator's word, against the orch's intake row at `full`.

### [LOW] orchengine package doc says the role carries no level text

**Location:** internal/orchengine/doc.go:49
**Issue:** The role now names `off` and `halts` in its rules and points at `lym beam autonomy`, which the package doc does not say.

### [LOW] Overview's beam entry omits the new verb

**Location:** docs/overview.md:983
**Issue:** The beam module entry lists every beam verb, the hidden ones included, but not `lym beam autonomy`.

### [LOW] Adopt row does not exclude `--take-hold`

**Location:** internal/stopclass/actions.go#ActionAdopt
**Issue:** The shell guard refuses `lym adopt --take-hold` to every session as the operator's call, and the overview says the same.
The row gives the orch `lym adopt` at `full` without that limit.

### [LOW] Held cell at full is not squared with "full is full"

**Location:** internal/stopclass/actions.go#ActionAcceptHeld
**Issue:** The operator decided that the orch decides every cell at `full` and never stops to ask.
This row's `full` cell holds the run for a knock-off, and the diff does not say whether that stays as a safeguard.

## Rejected

- Lens code-affected-set, the beam group's `Short` and `Long` omit `lym beam autonomy`: they describe the module's purpose and omit other verbs such as `dobby` and `autonomy-set` too, so no enumeration goes stale.
- Lens code-affected-set, the hub-wide write guard refuses a beam orch while the cells read `orch`: the refusal names the way forward (the hub orch from the prime), and that bound is a trust-boundary guard the table need not restate.
- Lens code-scope, no `Pattern-Departure:` trailer for the prompt pointing at `lym beam autonomy` instead of stating the level: `PATTERN-autonomy-module` forbids a level-specific prompt, the constraint wins by this review's rules, and the change description states the reason. A prompt that varies by level would break the constraint.
- Lens code-scope, the "not awaiting" escalation race under Seen: the entry's Idea and operator decisions ask for the table and the levelled rules, and none asks to fix that race. It stays outside this change, as the change description says.

## Settled focus questions

- Enforcement: queue moves, cancel, deploy, heddle writes and hub-wide config writes carry no level-keyed guard; their guards key on session kind alone, so they let the orch act at `full` and leave `off` and `halts` to the role text as before. Adopt keeps `--take-hold` refused to every session (F11). The texts the verbs print are F3 and F4.
- Cells still reading operator at `full`: setting `beam.autonomy` follows the operator decision, and ending a pull request's review follows `PATTERN-landing`. The profile row's triage half (F2) and the held cell (F12) are open.
- Rows: every kind the Idea lists has a row. The prompt points at `lym beam autonomy` instead of stating the level, which `PATTERN-autonomy-module` requires.
- Reporting: every `orch, reports` cell is at `full`, and no `halts` cell gains the mark. The pane channel agrees with the role's Slack rule that status lines go to the pane alone.
- `lym beam autonomy` reads the same chain the autonomy module reads for its orch (`worktree.WorktreeName`). An invalid value prints `off` with `read: false` and fails the verb, as `runVerb` prints a refusal. A failed read with no refusal prints `off` and succeeds.
