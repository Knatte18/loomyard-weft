```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**Affected sets**

1. **New package `internal/actionconfig` and module `action`**
   - Covered: `configreg.Modules`, the hub-wide flag test, the strictness set in `cmd/lym`, the degrading callers in `PATTERN-config-layers`, the overview package tree, and the help that lists the modules from the registry.
   - **Not covered:** the import set the diff declares for it in `PATTERN-leaf-packages` (finding 1).
2. **`OpenMapShapes` also shaping per-name maps**
   - Covered: `SetValues`, `SetSparse`, and the `Spec` and `configengine` docs.
   - The other two users, `gateslot` and `driftengine`, declare shapes for open maps. The new helper only acts on a per-name path that has a shape and an empty template.
3. **New kind `action` and handle letter `A`**
   - Covered: `normalizeTask`, handles, layers, render, view, hub view, listing, `board.html`, board `doc.go`, both heddle glossaries, the weaving glossary, the entry-types spec and the overview.
   - Every consumer outside `boardengine` that tests for an empty status either tests the kind first (`dobbytriage`, `starts`, `dobbyreads`, `fronttask`, `rolerequests`) or reads a run's own entry (`adoptcli/fixloop`, `pairteardown`).
   - **Not covered:** the root `README.md` (finding 2) and the `set-deps` help (finding 3).
4. **Field `script` and stamp `operator_release`**
   - Covered: the replay table, `scopeChanged`, event values, `BriefTask`, `ViewEntry`, `UpsertPayloadKeys`, the upsert usage and help, `list --text`, and the CLI `doc.go`.
5. **`releases` and the draft rule now covering actions**
   - Covered: `stampReleases`, `checkParkedReleases`, `checkArrasReleases` (limited to tasks), `checkMovable`, and their docs.
   - `PlanReleases` stays limited to tasks.
6. **Cycle check moved to `checkCycle`, `releasedFiling` returned for every raddle filing**
   - Covered: `validateWrite`, `FileFrontTask`, and the result unwrapping in the write section.
7. **Autonomy row `set-action-script` and the two widened texts**
   - Covered: `actionOrder`, `actionTable`, `AutonomyTableKeys`, `TestDecide_ActionRows` and the rendered overview block.
   - `orch-role.md` and `board-policy-operator-word-spec.md` point at the table and restate no cell, so they stay right.
8. **Hub view: `remove` op, status refusals, `anyRow`, `projects`**
   - Covered: the callers, the tests and `docs/hub-view.md`. Board writes still run in process, as `PATTERN-hub-view` requires.
9. **Declared PATTERN changes and commit trailers**
   - The directive declares no PATTERN change, and no commit in the range carries a trailer.

**Findings**

1. **BLOCKING, `design`: `pattern/PATTERN-leaf-packages.md`, section `internal/actionconfig`**
   - Summary: the new rule says the package "Imports only the standard library, `configengine` and `gopkg.in/yaml.v3`", but the package also imports `internal/yamlengine`. The code breaks the closed import set that the same diff declares.
   - Evidence: `internal/actionconfig/config.go:15` imports `internal/yamlengine`, and `ConfigSpec` uses `yamlengine.Shape` at lines 76-82. The rule text is in the `pattern/PATTERN-leaf-packages.md` hunk, under `## internal/actionconfig`.
   - Cause: commit `92866ac27` added the import after `8e1952112` wrote the rule, and did not update it.
   - Fix: add `yamlengine` to that section's import list, or build the shape without importing it.

2. **LOW, `consistency`: `README.md:218`**
   - Summary: "Names at a glance" still defines the board as "the hub's list of tasks, notes and projects", which leaves out actions. The diff updated the same definition in the overview and in both glossaries.
   - Evidence: `README.md:218`.
   - Fix: name actions there too.

3. **LOW, `consistency`: `internal/boardcli/cli.go:1208-1210`**
   - Summary: the `set-deps` help still says it replaces the `depends_on` "for a task or a note". The verb also takes an action, and on one it has rules the help does not mention: a wait inside an open beam is refused, as is any change while the action is running or done.
   - Evidence: `internal/boardcli/cli.go:1208` and `:1210`. `action_test.go` drives `SetDeps` with an action as the wait, and `Store.SetDeps` has no kind limit in the diff.
   - Fix: name an action in the short and long text. The file is at its ratchet of 1441 lines, so reword the existing lines instead of adding any.

4. **NIT, `consistency`: `internal/boardengine/owners.go:59`**
   - Summary: the comment on `OwnerEntry.IsTask` says "a task and not a note or a project", which no longer lists every other kind.
   - Evidence: `internal/boardengine/owners.go:59`.
   - Fix: "reports whether the entry is a task".

**Tool calls**

1. Searched for texts that list the kinds or handle letters. My context held only the diff's own hits.
2. Searched for texts that mirror a guarded config key or list the entry fields. The specs and docs outside the diff were not in context.
3. Searched for status and layer consumers outside `boardengine`. The earlier search covered only the kind constants.
4. Read `PATTERN-hub-view` and part of `PATTERN-leaf-packages`, and searched for tests naming leaf packages. The earlier output was cut off before those texts.
5. Read the config and autonomy lines of `orch-role.md`, the kind checks in `raddleparser`, the board template, the CLI short texts, `owners.go` and the README table. None were in context.
6. Searched the specs, stencils and docs for `depends_on`, and read `foreignwaits.go` and the callers of the renamed hub view functions. None were in context.

I created no throwaway repository.
