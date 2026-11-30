---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/hubdefaults.go:73
    summary: "The move re-encodes each hub value through fmt.Sprint and the template's leaf tag, so a value the old lookup refused can reach the prime as a valid one: a quoted autonomy \"true\" or \"on\" lands as boolean true, and a non-bool scalar such as autonomy 1 is retagged !!bool and may leave the prime's beam.yaml unparseable, which fails every later walk."
    fix: "In MoveHubDefaultsToPrime, run checkTaskSetting(setting.Key, setting.Value, <the board file's path>, false) on each setting before it moves. A setting it refuses does not move: leave it in the board file (DropHubDefaults skips it), and give HubDefaultSetting a field that MoveLine reads to say the value was refused and kept, naming the refusal's way forward. A setting it accepts moves as the checked text, which is what the lookup would have answered. Add TestMoveHubDefaultsToPrime rows for autonomy \"true\" (quoted, kept in the board), autonomy full (moves as full), window_placement \"\" (moves as an empty string) and autonomy 1 (kept in the board). Unverified: whether yaml.v3 can decode the !!bool 1 that scalarSetTag writes today; this fix does not depend on it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/hubreconcile/beamdefaults.go:65
    summary: "f.Commit commits the prime's beam.yaml as it stands on disk, so an operator's uncommitted or staged edits to that file go into lym's move commit and its detached push, with nothing checking that the file was clean."
    fix: "In moveBeamDefaultsToPrime, before MoveHubDefaultsToPrime, check whether the prime's beam.yaml differs from its committed version (git diff, staged or unstaged, through the Fabric handle f). When it does, log it, leave both files as they are, and return false, nil, nil, as the mid-merge branch does, so the next walk tries again. Extend the hubreconcile doc and the function's doc comment to say a dirty prime file defers the move. Unverified: which Fabric method reports a dirty path; if none exists, add one to fabricengine, which owns git on the worktree."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/hubreconcile/beamdefaults.go:75
    summary: "The board drop and the prime commit reach other machines through two unordered detached pushes. A machine that pulls the board before its prime holds the move commit resolves the template for every key the walk moved, with both an older build and this one, until its prime checkout pulls that commit."
    fix: "Two choices for the parent. (a) Accept the window, and state it in the change description's Merge danger section (see F4). (b) Defer the board drop: in the walk that commits the move, drop from the board only the keys the prime already set (PrimeSets), and drop a moved key on a later walk, once the prime's upstream branch holds a beam.yaml that sets it. That keeps an older build's fallback until the prime commit is on origin. It does not close the window for this build, whose lookup no longer reads the board. Unverified: a fabricengine call that reads a file at the prime's upstream ref."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section claims an older build \"finds the value in the prime instead, so the value it resolves stays the same\". The diff does not bear that out on a machine whose prime has not yet pulled the move commit (F3): there the board's value is gone and the template decides."
    fix: "In _lym/landing/summary.md's Merge danger section, replace the two sentences starting \"Until each machine runs this build\" with text saying that on each machine other than the walking one, a moved value is resolved as the template's until that machine's prime pulls the move commit, whatever build it runs. Keep the **Door:** one-way and **Blast radius:** config lines as they are."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/ensure_integration_test.go:843
    summary: "No test pins the skip and failure paths of moveBeamDefaultsToPrime: the prime mid-merge skip, the prime file's restore after a failed commit, and the value kept in both files when the hub-wide commit fails after the prime commit, followed by a next walk that only drops it."
    fix: "Add rows or tests in internal/hubreconcile beside TestEnsure_MovesTheBoardsPerTaskBeamSettingsIntoThePrime. (1) A prime mid-merge: after Ensure, both beam.yaml files are unchanged and the stamp is stale. (2) A hub-wide write that fails after the move, through walkHooks.afterHubWideWrite returning an error: the board's beam.yaml is restored with its per-task keys, the prime holds the moved commit, and a second Ensure drops the keys from the board with no second prime commit. Unverified: that the external test package can reach walkHooks through an export_test.go hook; if not, put case (2) in an internal test of package hubreconcile."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/configcli/configcli_test.go:1665
    summary: "Two pass branches of refuseDefaultDenied have no TestDispatchLayers row: a write of another key to a board file that still holds a per-task key, and an editor save that keeps an existing per-task key unchanged. Both are needed before the first walk on a hub an older build left with such a key."
    fix: "Add two TestDispatchLayers rows on module beam, layer default, each with seedBoard \"max_runs: 3\\nautonomy: true\\n\": a --set max_runs=2 that succeeds and leaves autonomy: true in the board file, and an editor save of \"max_runs: 4\\nautonomy: true\\n\" that succeeds. Each asserts the file contents with assertFile or a read, and wantCommits for one commit more than the seed."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:155
    summary: "The Config reinterpretation rule line still says a meaning change ships a configreg.Reinterpretation, applied once per hub behind its board marker. The background's per-task section now carves out the unmarked walk step that moves the per-task beam settings, so the background contradicts itself."
    fix: "Append a sentence to the Rule line at pattern/PATTERN-config-layers.md:155: the per-task beam settings that the hub's default beam.yaml still holds move into the prime's own beam.yaml through hubreconcile's walk step on every walk, with no marker, as the per-task section describes. Leave PATTERN.md's one-line entry unchanged, since this round's directive declares no change to it."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/hubdefaults.go:73
    summary: "A hub value that carries an envsource marker moves raw. The old lookup expanded it against the board dir's .env, and the new one expands it against the prime anchor's .env, so a variable defined only in the board's .env resolves differently or fails."
    fix: "In MoveHubDefaultsToPrime, expand a text value holding ${ with envsource.Build(boardDir) before it moves, and write the expanded text into the prime. MoveLine then names the expanded value, and the new TestMoveHubDefaultsToPrime row for a marker asserts it. Alternatively, keep a value that holds a marker in the board file and flag it in its MoveLine with a way forward, as F1 does for a refused value."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/hubdefaults.go:28
    summary: "When the prime commit lands but the hub-wide board commit fails, no notice is mailed. The next walk sees PrimeSets and mails that the value \"is dropped ... since the prime's own beam.yaml sets the key\", so the orch is never told that the value moved into the prime."
    fix: "In HubDefaultSetting.MoveLine's PrimeSets branch, say that the prime's own beam.yaml sets the key, whether its value came from an earlier move or from the operator, and that the default file's value is dropped. Then the line holds after a failed walk too. Alternatively, when PrimeSets holds and the prime's value equals the default file's, word it as a completed move."
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: internal/configcli/hubwide.go:354
    summary: "A lym config beam --layer default --set of a per-task key to the value the board file already holds passes and reports \"edited and committed\", although the goal says --layer default refuses these keys. The doc comment's \"Only a key the write set ... is refused\" also misstates it, since a key the write set to its existing value passes."
    fix: "In setHubWide, refuse before the write when any --set pair names a key in module.DefaultDenied. That needs the pair keys at the call site: pass them in, or have the set path's layerWrite expose them. Keep refuseDefaultDenied's before/after comparison for the editor path only. Rewrite refuseDefaultDenied's doc comment to say that an editor save passes a per-task key it keeps at its existing value. Add a TestDispatchLayers row: seedBoard \"autonomy: true\\n\", --set autonomy=true, wantCode 1. Unverified: how the set path's layerWrite closure is built in internal/configcli; read it before choosing where the keys enter."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/hubdefaults_test.go:217
    summary: "No test reaches the HubDefaultSettings error path for a board or prime beam.yaml that does not parse, which fails the hub-wide write on every walk."
    fix: "Add a test in internal/dobbyengine/hubdefaults_test.go that writes \"autonomy: [\\n\" as the board's beam.yaml and asserts that HubDefaultSettings returns an error matching configengine.ErrInvalid through errors.Is. Add a second case with the malformed file in the prime."
---

### [MEDIUM] Re-encoding through fmt.Sprint changes what a refused hub value means

**Location:** internal/dobbyengine/hubdefaults.go:73

**Issue:** `MoveHubDefaultsToPrime` turns each value into text with `fmt.Sprint` and writes it with `configengine.Set`. `yamlengine.scalarSetTag` then retags that text by the template leaf (`internal/yamlengine/set.go:324-349`). A quoted `autonomy: "true"` is a string, which `checkTaskSetting` (`internal/dobbyengine/config.go:266-274`) refuses. Once moved, it decodes as bool true, so tasks that halted on a refusal now run with autonomy on. An integer such as `autonomy: 1` is written under `!!bool`, which may not decode, and `HubDefaultSettings` parses the prime file on every walk.

### [MEDIUM] The move commit sweeps up uncommitted edits to the prime's beam.yaml

**Location:** internal/hubreconcile/beamdefaults.go:65

**Issue:** `Fabric.Commit` stages the named files as they are on disk and then spawns a detached push (`internal/fabricengine/commit.go`). `moveBeamDefaultsToPrime` checks for a merge but not for a dirty `beam.yaml`, so an operator's work-in-progress edit is committed and pushed under lym's message.

### [MEDIUM] Other machines lose a moved value until their prime pulls the move commit

**Location:** internal/hubreconcile/beamdefaults.go:75

**Issue:** The prime commit's push is spawned inside the hub-wide write. The board commit's push goes through `spawnBoardSync` (`internal/hubreconcile/walk.go`). Both are detached and unordered. Another machine's board sync brings the drop, while its prime checkout keeps the old `beam.yaml` until it pulls. Its lookup then answers the template: the new build reads no board, and an older build finds the board's value gone. Whether to accept that window or defer the drop is the parent's call.

### [MEDIUM] The Merge danger claim about older builds does not hold

**Location:** _lym/landing/summary.md

**Issue:** The change description says an older build "finds the value in the prime instead, so the value it resolves stays the same". On every machine but the walking one, that holds only once that machine's prime has pulled the move commit (F3).

### [MEDIUM] The move's skip and failure paths are untested

**Location:** internal/hubreconcile/ensure_integration_test.go:843

**Issue:** `TestEnsure_MovesTheBoardsPerTaskBeamSettingsIntoThePrime` drives only the success path. Three behaviours have no test that would fail if they broke: the mid-merge skip, the prime restore and the "both files, never neither" recovery that `moveBeamDefaultsToPrime`'s doc comment claims.

### [MEDIUM] refuseDefaultDenied's pass branches have no test row

**Location:** internal/configcli/configcli_test.go:1665

**Issue:** The new rows seed only `max_runs: 3`. A write of another key to a file that still holds a per-task key, and an editor save that keeps one unchanged, are both claimed in the change description. No row reaches either branch.

### [MEDIUM] The Config reinterpretation rule line contradicts the per-task carve-out

**Location:** pattern/PATTERN-config-layers.md:155

**Issue:** The rule line requires a marked `configreg.Reinterpretation` for a meaning change. The diff adds the walk-step exception only in the per-task section (lines 140-141). The `Pattern-Departure:` trailer on a37cae2ec does hold:
- `Reinterpretation.Rewrite` receives and returns only the hub base file's bytes (`internal/configreg/configreg.go:107-117`, `internal/hubreconcile/reinterpret.go:53-90`), so a reinterpretation cannot commit the prime;
- the entry's rule therefore forbids the answer key's move into P0.

The rule line itself still needs the exception.

### [LOW] An envsource marker in a moved value expands against a different .env

**Location:** internal/dobbyengine/hubdefaults.go:73

**Issue:** The removed lookup branch expanded a board value with `envsource.Build(boardDir)`. The moved raw value now expands with `envsource.Build` of the prime anchor (`internal/dobbyengine/tasksetting.go:114`, `internal/envsource/envsource.go:27`).

### [LOW] The notice misreports a move whose board commit failed

**Location:** internal/dobbyengine/hubdefaults.go:28

**Issue:** `reconcileHubWide` mails notices only after the board commit lands. After a failed commit, the next walk's line says the prime's own setting decided. In fact the value is one lym moved there.

### [LOW] A set to the value the board file already holds is not refused

**Location:** internal/configcli/hubwide.go:354

**Issue:** `refuseDefaultDenied` compares whole files, so `--set autonomy=true` on a file holding `autonomy: true` passes the `reflect.DeepEqual` check. The verb then reports success for a key the lookup ignores. The goal says `--layer default` refuses these keys.

### [LOW] HubDefaultSettings' parse-error path has no test

**Location:** internal/dobbyengine/hubdefaults_test.go:217

**Issue:** `layerValues` returns a `MarkInvalid` error for malformed YAML (`internal/dobbyengine/hubdefaults.go:98-114`), and no row writes such a file.

## Rejected

- code-correctness NIT on `copyStagedToHub` staging the template base: `beam` is no seed-only module, and a hub's `BaseScaffold` for it is the sparse header. The template's per-task keys never reach the staged base, so the case cannot arise. The fork itself marked it unverified.
- code-tests LOW on `protectedParentWayForward` in `internal/fabricengine/pushclassified.go` having no test: the hunk rewrites the wording of a pre-existing, untested message. That is the static prose of a refusal's text, which the rubric exempts from coverage. `PATTERN-refusal-way-forward` governs webster, shed and loom refusals, not this fabric one.
- code-affected-set's claim that the `Pattern-Departure:` trailer names an entry that does not forbid the answer key's way: rejected, since a `configreg.Reinterpretation` can rewrite only the hub base file's bytes and cannot commit the prime, so the entry's rule forbids the move the answer key asks for. Its rule-text contradiction is kept as F7.
- code-scope found every change traced and every goal point built: confirmed. `beam.max_runs` was weighed with its reason recorded, since only each worktree's own stack reads it and the prime's file never reaches a beam's stack. `beam.hub_max_runs` is untouched.
