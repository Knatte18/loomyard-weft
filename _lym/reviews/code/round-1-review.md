---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:33
    summary: The Goal's heddle store changes (write repo-orch-rules, add operator-rules, remove orch-operator-rules, operator-profile and motif-threshold) are deferred to after landing with no actor or board note, so every moved rule renders twice until someone applies them
    fix: "Leave the code as it stands and defer this finding to the run's parent. The parent either rules the post-landing deferral accepted, or files a board note naming the heddle writes the change description's Design decisions list, to apply once the landed lym is installed. That note should also settle the planned repo-orch-rules text keeping the Haiku 100k context bound, which internal/heddleengine/placement-rules.md section 4 forbids (a rule names no count, model or bound). Until those writes land, the change description's opening claim that every rule now stands once is untrue, so the fixer rewrites that line in _lym/landing/summary.md to say each rule stands once in the shipped text, with the heddle entries applied after landing."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:46
    summary: "Blast radius `orch` names less than the diff can break: the diff also changes the shipped lym-plan-edits-before-gate entry that every agent loads through agents-file, the board-policy skill every recipe- and profile-picking role loads, and the darn writer's stencils"
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line `**Blast radius:** orch` to `**Blast radius:** agents`. Keep `**Door:** two-way`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/rules.go:53
    summary: "The --help Long text states two render orders for a new entry: the new paragraph gives it the legacy entry's order, the closing paragraph still says flatly `A new entry takes render order %d`"
    fix: "In rulesCmd's Long text in internal/orchcli/rules.go, change `A new\\nentry takes render order %d; an existing one keeps its order.` to read `A new entry takes render order %d, or the order of the entry it takes over; an existing one keeps its order.`, rewrapping the raw string's lines as needed. The Sprintf arguments stay as they are."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/rules.go:128
    summary: A legacy orch-rules entry taken over by applyOrchRules hands on its order but drops its when condition, so a hub whose legacy entry carried --when-tracks renders the rules everywhere after the first write
    fix: "In applyOrchRules in internal/orchcli/rules.go, inside the `if legacyExists` block under `if !exists`, also carry the condition: when legacy.When is not nil, set `tracks := legacy.When.Tracks` and `patch.Tracks = &tracks`. heddleengine.Patch.Tracks is a *string and heddleengine.Condition.Tracks a string (internal/heddleengine/store.go:286-289), both exported. Widen the applyOrchRules doc comment to say the new entry takes the legacy entry's order and condition."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-findings.md:34
    summary: The new line says the repository's orch rules hold only what holds for this repository alone, while the unchanged lines above still send a lym-bug workaround that only orchs apply into those same rules
    fix: "In contracts/orchrole/role-findings.md, change the added line `They hold only what holds for this repository alone:` to `Besides such a workaround, they hold only what holds for this repository alone:` and leave the line after it unchanged."
---

### [MEDIUM] Heddle store changes the Goal asks for are deferred with no owner

**Location:** `_lym/landing/summary.md:33`

**Issue:** The Goal asks for `repo-orch-rules` to hold only the repository's rules, for a new operator-layer `operator-rules` entry, and for `orch-operator-rules`, `operator-profile` and `motif-threshold` to be removed.
`lym heddle list` still shows all the old entries and none of the new ones.
The change description defers them to after landing, and the reason is sound: removing them first would drop the rules from the orch until the new binary is installed.
But no one is named to apply them, and no board note records them.
Until they land, the orch prompt and the board-policy skill render each moved rule twice, against the Aim's "each stands once".
The store sits outside the committed diff, so only the parent can settle this.

### [MEDIUM] Blast radius understates what the diff reaches

**Location:** `_lym/landing/summary.md:46`

**Issue:** The diff changes `lym-plan-edits-before-gate`, which renders into `CLAUDE.local.md` and `AGENTS.override.md` for every agent.
It also changes the board-policy skill that triage, board sessions and recipe pickers load, and both darn make-change fragments.
Any of these can go wrong outside the orch, so `orch` names less than the diff can break.
Door `two-way` holds: the code change deletes the legacy entry only on a later operator write, and no format another binary reads changes.

### [LOW] Help text gives two orders for a new entry

**Location:** `internal/orchcli/rules.go:53`

**Issue:** The new paragraph says the next write gives the new entry the legacy entry's render order.
The unchanged closing paragraph still says that a new entry takes `orchRulesOrder`, with no exception.

### [LOW] Legacy entry's condition is lost on takeover

**Location:** `internal/orchcli/rules.go:128`

**Issue:** `applyOrchRules` copies only `legacy.Order` into the new entry's patch.
A `when` condition set on `orch-rules` with `lym heddle set --when-tracks` is dropped, so the rules start to render in every repository.

### [LOW] Two placement rules for an orch-only lym workaround

**Location:** `contracts/orchrole/role-findings.md:34`

**Issue:** Lines 21-24 put a lym-bug workaround that only orchs apply into the orch rules.
The new closing line says those rules hold only what holds for this repository alone, so the two lines disagree on where such a workaround goes.

## Rejected

- Lens code-affected-set, board-policy autonomy pointer (`board-policy.md:4` says "its autonomy mail" and names no path under `contracts/stencils/autonomy/`): the Goal gives that path as the reason the old "autonomy file" pointer was wrong, and does not ask for the path to be written in.
  The board-policy skill renders in every hub, where lym's `contracts/` tree cannot be read, and the orch role itself says a level's asks reach the orch as the autonomy module's mail.
  So "autonomy mail" is the correct carrier to name.

## Focus notes

- `rules.go`: `lym orch rules --from` writes `repo-orch-rules`.
  A hub that holds only `orch-rules` keeps rendering it, and the next write removes it and keeps its order, with no duplicate or lost entry (F3 and F4 are the only gaps).
- Orch role: every hub-wide rule the Goal lists is present once.
  The orch note (`orch-role.md:437`) and creel cross-hub mail (`orch-role.md:414-421`) were already shipped.
  No repository-only rule leaks in.
- Board policy: each rule stands once, the autonomy exceptions and `ly:board` mechanics are gone, the motif threshold replaces "tapestry-sized work", and all eight profiles from `lym board profiles` are stated with no model or bound.
- Rules and entries to drop, remove or add: only the shipped side lands in the diff (F1).
  No rule was weakened in the move: each dropped board-policy rule has another carrier, checked by lens code-affected-set.
- Darn fragments and `lym-plan-edits-before-gate`: only the after-measurement note and the batching repeat are removed.
- Change description and commits: the commit messages match their hunks.
  The blast radius is too narrow (F2), and the "stands once" claim is premature (F1).
- `rules_test.go`: two rows and one assertion were added to the existing table test.
  Nothing was loosened, and nothing duplicates existing coverage.
