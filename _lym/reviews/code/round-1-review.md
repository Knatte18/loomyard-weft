---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reinterpret.go#retiredFlag
    summary: "A worktree's local beam.yaml holding `autonomy: unattended` is flagged with the way forward `lym config beam --set autonomy=full`. That command writes the worktree's own file, the local layer still wins and still refuses, so the way forward leaves the worktree broken. The local layer is the one Seed-Child writes from run_settings, so live task worktrees are the likely carriers."
    fix: "In internal/dobbyengine/reinterpret.go, have flagRetiredValues tell retiredFlag whether `path` is the local file (compare it with `configengine.LocalFile(worktree.Anchor, beamsetting.Module)`). retiredFlag then renders the command as `lym config beam --layer local --set <key>=<value>` for a local-file hit, and keeps `lym config beam --set <key>=<value>` for the worktree file. Update the expected flag text of the local-file row in TestReinterpretAutonomyFull (internal/dobbyengine/reinterpret_test.go:431-437), and of any local-file row in TestReinterpretPerTaskSettings or TestReinterpretPullRequestModes, which share retiredFlag."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/hubreconcile/reinterpret.go#carryBeamTaskSettings
    summary: "The worktree flags of beam-autonomy-full reach only the worktrees of the machine whose walk first applies it, since the board marker is shared hub-wide. On every other machine of the hub, a worktree's own or local beam.yaml holding `unattended` is neither rewritten nor flagged. There hubgeom.Autonomy reads the refused value as false, so a task set to full autonomy silently relays every halt, and the dobby lookup refuses. The file's own comment at reinterpret.go:113 names this exact limit as the reason the per-machine marker exists."
    fix: "Add a per-machine step to internal/hubreconcile/reinterpret.go, modelled on carryBeamTaskSettings and guarded by `geom.carriedMarker(dobbyengine.AutonomyFullReinterpretationID)`. It calls a new exported dobbyengine function that, for each told non-prime worktree, rewrites a local-layer `autonomy: unattended` to `full` through `configengine.Set(dirs, ConfigSpec(), configengine.LayerLocal, ...)`. The local layer is untracked and mirrors the entry's run_settings, which the walk already renames. The function flags a tracked worktree file that still sets it, through retiredFlag. The step mails its lines through notifyCarriedSettings or a sibling, and is called from Ensure's walk in internal/hubreconcile/walk.go beside carryBeamTaskSettings. Add a hubreconcile test row that a second machine's walk, with the board marker already present, still rewrites the local layer."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:431
    summary: "The change description's `## Merge danger` names blast radius `config`, and its migration section never says that the first upgraded machine's walk writes `full` into the shared hub beam.yaml, profiles.yaml and board.json run_settings. Every machine of the hub still on an older build then refuses the beam config and those entries' seeds, so what can break is the hub's runs on other machines, not one module's config."
    fix: "In _lym/landing/summary.md, change the `**Blast radius:**` line to `hub`. Add one bullet under `## Carrying a hub across the rename`: the walk of the first machine on the new build rewrites `unattended` to `full` in the hub's shared files and board entries, which an older build refuses, so every machine of a hub that holds `unattended` must take the new build together."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/carry_test.go:100
    summary: "No test row holds both a renamed pull_request value and `autonomy: unattended` in one entry's run_settings. So the new loop of RenameRunSettingsValues over both rename sets is unpinned: both values renamed in one pass, and the lines returned with pull_request first."
    fix: "In TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten (internal/hubreconcile/carry_test.go), add a case whose run_settings beam holds `pull_request: merge` and `autonomy: unattended`. Assert that the saved run_settings equal `{beam: {pull_request: trail, autonomy: full}}`. The table currently takes one key per row, so add this case as a separate subtest or widen the row to a settings map and a want map."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:13
    summary: "role-autonomy.md settles only notices stamped `false`, `true` or `full`. A halt notice the old build stamped `autonomy: unattended`, still unread or pending in the orch's state when the binary changes, matches no rule, so the orch may relay it or settle it under the wrong level."
    fix: "In contracts/orchrole/role-autonomy.md, under `## Whose value applies`, after the line `A notice reading true or full is settled under that level's rules, whichever orch it reaches.`, add the line: A notice reading `unattended`, stamped before that level was renamed `full`, is settled as `full`."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: docs/research/bolt-readme-settings-study.md:57
    summary: "The board entry renames the level everywhere, the docs included, but the diff leaves `docs/research/` naming the level `unattended`. For example, bolt-readme-settings-study.md:57 lists the levels `off`, `on`, `unattended`, and orch-unattended-rules.md describes the rules for `beam.autonomy: unattended`. The change description keeps them as dated records, an exception the answer key does not make."
    fix: "Defer to the run's parent, who picks one of two choices. Either accept the gap and record that dated research documents keep the name they were written with. Or rename the level to `full` in the level-sense lines of docs/research/bolt-readme-settings-study.md and docs/research/orch-unattended-rules.md, and leave the plain no-operator-present uses elsewhere in docs/research/ alone."
---

### [MEDIUM] The way forward for a local-file `unattended` writes the wrong layer

**Location:** internal/dobbyengine/reinterpret.go#retiredFlag

**Issue:** `flagRetiredValues` reads each key through `ownTaskSetting`, which returns the topmost own layer that sets it (`configengine.TopLevelValue`), so a local-layer `unattended` is the file named in the flag.
`retiredFlag` always proposes `lym config beam --set autonomy=full`.
`--layer` defaults to the module's own file (internal/configcli/configcli.go:680), so the command writes the worktree file under a local layer that still holds `unattended` and still wins.
The new test pins this text for the local file (reinterpret_test.go:431-437).

### [MEDIUM] Worktrees on other machines are never flagged or carried across

**Location:** internal/hubreconcile/reinterpret.go#carryBeamTaskSettings

**Issue:** `applyReinterpretations` runs `ReinterpretAutonomyFull` once per hub, behind the board marker `reinterpreted-beam-autonomy-full`.
`hubWorktrees(worktrees)` lists only the walking machine's code worktrees.
The board's run_settings are renamed on every walk, but the local layers Seed-Child already wrote from them on other machines keep `unattended`.
On those machines `hubgeom.Autonomy` answers `AutonomyOff` with a once-per-episode warning, so the orch relays halts the operator set to be settled under full autonomy.
The Bouncer and circling seams still fail closed.
`carryBeamTaskSettings` uses a per-machine marker for this very reason (reinterpret.go:112-115).

### [LOW] Merge danger understates what a mixed-build hub breaks

**Location:** _lym/landing/summary.md:431

**Issue:** The door `one-way` is right.
The blast radius `config` and the migration section leave out that the rewrite pushes `full` into shared files and board entries that any older build on another machine refuses.
The template comment itself warns of that refusal.

### [LOW] No test covers both renames in one run_settings entry

**Location:** internal/hubreconcile/carry_test.go:100

**Issue:** Every row sets one key, so a regression that renamed only the first matching rename set, or broke the line order, would pass.

### [LOW] The orch role has no rule for a notice stamped `unattended`

**Location:** contracts/orchrole/role-autonomy.md:13

**Issue:** `StampAutonomy` writes the level text into the mail (internal/orchcli/notify.go:105).
A notice stamped before the upgrade carries `unattended`, which the role's new text no longer names.

### [LOW] Research documents keep the old level name

**Location:** docs/research/bolt-readme-settings-study.md:57

**Issue:** The writer chose to keep dated records as written, which is defensible.
But the amended entry says "everywhere", the docs included, and no added entry records the exception, so the parent rules on it.

## Rejected

- code-scope F1, glossary wording beyond G2: the entry's `## Seen` says the operator calls the setting "auto", and the nicknames entry reads it so, which grounds admitting "auto". "Never: unattended mode" and "highest level" follow from renaming the level's line. None of it is unrequested scope.

## Focus notes

- Walk ordering: `reconcileHubWide` runs `configsync.ReconcileHubWideAt`, which runs no value check, and then `applyReinterpretations`. `beam-autonomy-full` is `RunsWithoutFile`, so a hub with no beam.yaml still flags worktrees. A hub that never ran the earlier beam reinterpretations runs them in order before this one. No load that refuses `unattended` runs earlier in the walk.
- `flagRetiredValues`: for the existing callers, the flags and `pullRequestFiles` are unchanged. `retiredMeaning` gives "which keeps what it meant" for the autonomy key. Not a defect.
- `RenameRunSettingsValues`: it changes the entry map in place, as before. The line order is fixed, since each rename map holds one key. A boolean autonomy is skipped. Not a defect beyond F4.
- Persisted places: hub beam.yaml and profiles.yaml are rewritten, and board run_settings are renamed on every walk. Stop levels are never read back from records: `stopclass.Settle` takes them from the live lookup, so its panic cannot be reached. The orch state holds an iota level, which keeps its value across the rename. The remaining gaps are F1, F2 and F5.
