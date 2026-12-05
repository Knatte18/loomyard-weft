---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/rolerequests.go:66
    summary: "The Debug log in keyOn names a config key as separate module and key attributes, not in full as <module>.<dotted path> rendered by configengine.KeyName, against PATTERN-config-key-names."
    fix: "In internal/orchcli/rolerequests.go keyOn, replace the attributes `\"module\", key.module, \"key\", key.path` with one attribute `\"key\", configengine.KeyName(key.module, key.path)`, and add the import github.com/Knatte18/loomyard/internal/configengine. This is the form internal/hubgeom/beammodes.go:229 uses. configengine.KeyName is exported and already used by configreg, which orchcli imports."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/rolerequests.go:17
    summary: "rolerequests.go declares new copies of names that already exist as constants, against PATTERN-code-conventions' named-constants rule. The copies are the module names \"loom\" and \"drift\" and the key paths \"discussion.review_ask_parent\", \"code.review_ask_parent\", \"judge_ask_parent\" and \"notify_parent_on\"."
    fix: "Declare each name once in its owning engine and reference it from orchcli.
      (1) Export the loom module name in internal/loomengine, replacing the unexported `loomModule` at config.go:786, and use it for loomConfigModule.
      (2) Export driftengine's `configModule` (config.go:33) and `keyJudgeAskParent` (config.go:117), and use them for driftConfigModule and the drift path.
      (3) Move the key paths `discussion.review_ask_parent`, `code.review_ask_parent` and `notify_parent_on` into exported loomengine constants. Point internal/loomcli/parentseatwiring.go:32-35 and internal/loomcli/rownotice.go:20 at them, and use them in roleRequestKeys.
      Then delete the loomConfigModule and driftConfigModule constants in rolerequests.go.
      orchcli cannot import loomcli, since loomcli imports orchcli.
      Neither driftengine nor loomengine imports orchcli directly. A transitive import cycle through either engine is unverified: I grepped only for direct imports."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:132
    summary: "The Knock-offs section cites the knock-off row, which the rendered column now always leaves out: none at halts and lym at full (internal/stopclass/actions.go:277-279). The table intro says only that a left-out step is lym's 'or nobody's'. An orch at halts can no longer tell that no lym post comes, so it may leave a halt open that nobody ever posts. An orch at full cannot confirm that lym posts it."
    fix: "In contracts/orchrole/role-autonomy.md Knock-offs, replace the sentence opening \"Where the knock-off row has lym post a stall\" with text that states the behaviour per level. At `full`, lym posts a stall still standing after its chase, so never relay a halt you find no settling action for: leave it open, and lym posts it one `beam.halt_chase_min` interval after its chase. At `halts`, nobody posts it, so relay it yourself as a knock-off of class 6. Keep the closing clause \"so one halt gets one knock-off post\" with the full case."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:203
    summary: "The new 'Every settle below goes the same way' paragraph applies 'record the call first with lym loom decision add, then run lym loom resume' to every escalation bullet. That now covers a parent lock held too long, an exhausted bounce budget and a converged Bouncer, where the base text recorded no decision, and a lock release never stops a run. The Goal asked only to state once the steps the causes repeated."
    fix: "In contracts/orchrole/orch-role.md's escalations list, scope the paragraph to the review-escalation causes that carried the steps in the base text: the arbiter's own hand-on, cause `decision`, cause `stalemate`, a review loop out of rounds, and a design call the child cannot make. For example, open it with \"Every review escalation below, and a design call, settles the same way:\". Restore to the converged-Bouncer bullet its own `lym loom resume` in the task worktree after the accept. Leave the parent-lock and bounce-budget bullets with only their own steps."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/prompt_test.go:145
    summary: "The diff removes TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt's assertion that the autonomy file holds the whole AutonomyTable(), and carries no Loosened-Check trailer. The new tests check only one header line per autonomy file, and no other test compares a rendered file's body with the renderer."
    fix: "In TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt's per-file loop (internal/orchengine/prompt_test.go), add: `if name == autonomyLevelsRoleFile && !strings.Contains(string(data), AutonomyTable()) { t.Errorf(\"on-demand file %s lacks the whole autonomy table\", name) }`. Also add: `if name == autonomyRoleFile && !strings.Contains(string(data), AutonomyTableAt(stopclass.LevelOff)) { ... }`, since a nil Autonomy seam renders the off column. Unverified: that each assertion fails once the render drops the table body, since the gate was not run."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/orchcli/rolerequests.go:77
    summary: "The Goal's Bounds aim of about half the bytes an orch on a loomyard-like hub reads at start is not met. All four request keys may be set per task, so every pointer renders on every hub. orch-role.md drops from 44,672 to 36,553 bytes (about 18%), and role-autonomy.md from 22,472 to 20,545 bytes before rows are left out. The change description admits the shortfall, but no record entry accepts it."
    fix: "Leave the code in place and defer this finding to the run's parent. The Goal's own per-task rule makes every pointer render, so the diff cannot reach the byte aim without a ruling. The parent either accepts the reached figure as it stands, or files a board note for a new task that makes further cuts, such as a per-task signal that renders a pointer only for a run that sets the key."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-autonomy-table.md:22
    summary: "The background still says orchengine.AutonomyTable fills the role file's marker. role-autonomy.md is now filled by AutonomyTableAt's column, and only role-autonomy-levels.md gets AutonomyTable."
    fix: "In pattern/PATTERN-autonomy-table.md under 'The text renders the table', change the sentence to: \"`stopclass.RenderActions` renders the rows, and `orchengine.AutonomyTable` fills `role-autonomy-levels.md`'s marker with them; `stopclass.RenderActionsAt` renders one level's column, which `orchengine.AutonomyTableAt` fills `role-autonomy.md`'s marker with.\" Leave the rule line unchanged."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/orchengine/prompt_test.go:406
    summary: "TestRenderRoleFile_RendersWhatTheWorktreeHasActive and TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt are narrow tests of one function. The second is the nil-seam, every-request-on case of the first, so one broad table test could hold both."
    fix: "Fold TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt into TestRenderRoleFile_RendersWhatTheWorktreeHasActive. Add a row with nil Autonomy and Requests seams, which expects every request file named and the `| Action | off |` header. Run its per-on-demand-file checks for every row: the file opens with its heading, keeps no `{{`, and is named in the role when its request is on or it is no request file. Then delete the folded test. Unverified: that the merged test still fails for each break the two tests caught apart."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/orchcli/rolerequests_test.go:145
    summary: "The settablePerTask(key) == true assertion pins today's module specs, not behaviour roleRequests relies on. If a module marks one of these keys hub-only, roleRequests falls back to keyOn correctly, yet this test fails."
    fix: "Delete the `if !settablePerTask(key) { ... }` block in TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest. Rename the test to TestRoleRequestKeys_NameARegisteredKeyForEveryRequest, and update its file header to say it pins that every request reads a registered config key. Keep the CheckSettingKey and coverage assertions."
---

### [BLOCKING] A config key logged as split module and key attributes

**Location:** internal/orchcli/rolerequests.go:66

**Issue:** `PATTERN-config-key-names` asks that a message name a config key in full, rendered by `configengine.KeyName`.
The new Debug line in `keyOn` logs `"module", key.module, "key", key.path` instead.
The repository's own log lines that name a key, such as `internal/hubgeom/beammodes.go:229`, pass `configengine.KeyName(...)`.

### [BLOCKING] Module names and key paths repeated as new literals

**Location:** internal/orchcli/rolerequests.go:17

**Issue:** `PATTERN-code-conventions` asks that a name that can go stale be one named constant, declared once and referenced everywhere.
`rolerequests.go` declares `"loom"` and `"drift"` again, though `internal/loomengine/config.go:786` and `internal/driftengine/config.go:33` already hold them.
It also writes the four key paths as literals, though `internal/loomcli/parentseatwiring.go:34-35`, `internal/driftengine/config.go:117` and `internal/loomcli/rownotice.go:20` already declare them.
`TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest` checks that each key still exists, so a rename fails a test.
The pattern still forbids the copy.

### [MEDIUM] The knock-off cross-reference names a row the column always leaves out

**Location:** contracts/orchrole/role-autonomy.md:132

**Issue:** The knock-off row reads `none` at halts and `lym` at full (`internal/stopclass/actions.go:277-279`), so `RenderActionsAt` drops it at every level an orch reads this file for.
Before this change the orch read that row's cells in the full table and knew whether lym would post a stall it left open.
Now the intro says only that a left-out step is lym's or nobody's.
At halts the orch may follow "leave it open" for a halt nobody will ever post, so a knock-off is lost.
The Goal's Bounds rule that nothing an orch must do is lost covers this.

### [MEDIUM] The escalation preamble adds record-and-resume steps to cases that never had them

**Location:** contracts/orchrole/orch-role.md:203

**Issue:** The base text tied the decision step and the resume to the review causes, the out-of-rounds case and the design call.
The new "Every settle below goes the same way" paragraph governs every bullet in the list.
That includes "A parent lock held too long", whose own text says a release never stops a run, and the bounce-budget and converged-Bouncer bullets, which recorded no decision.
The Goal asked to state the repeated steps once, not to extend them, and the stencil-wording rule flags a rule the diff changes unasked.

### [MEDIUM] Autonomy file body check removed without a Loosened-Check trailer

**Location:** internal/orchengine/prompt_test.go:145

**Issue:** The base test asserted that `role-autonomy.md` contains all of `AutonomyTable()`.
The diff removes that assertion.
Its replacements in `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` check only the header line of `role-autonomy.md` and of `role-autonomy-levels.md`.
`TestOverviewAutonomyTable_MatchesTheRenderer` compares `docs/overview.md`, not a rendered file, so no test now holds the body of either autonomy file.
Neither commit carries a `Loosened-Check:` trailer.

### [MEDIUM] The Goal's byte aim is unmet, and the per-worktree request view changes nothing today

**Location:** internal/orchcli/rolerequests.go:77

**Issue:** The Goal's Bounds set "about half the bytes an orch on a hub like loomyard reads at start" as the aim.
`settablePerTask` is true for all four keys today, so `roleRequests` never reads config, and every pointer renders on every hub.
The role shrinks by about 18% and the autonomy file by its left-out rows.
The change description's Sizes section says so, but the shortfall against the aim needs the parent's ruling, since the Goal's own per-task rule causes it.

### [LOW] PATTERN-autonomy-table background describes the old fill

**Location:** pattern/PATTERN-autonomy-table.md:22

**Issue:** The background says `orchengine.AutonomyTable` fills "the role file's marker".
After this change `role-autonomy.md` holds `AutonomyTableAt`'s column, and the whole table goes to `role-autonomy-levels.md`.
The rule itself still holds; only its background text is stale.

### [LOW] Two narrow tests of RenderRoleFile that one table test could hold

**Location:** internal/orchengine/prompt_test.go:406

**Issue:** The edited `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt` now pins the nil-seam case, where every request is on and every file is named.
That case is one more row of the new `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` table.
The repository keeps few broad tests.

### [LOW] The test pins module specs, not behaviour roleRequests relies on

**Location:** internal/orchcli/rolerequests_test.go:145

**Issue:** `roleRequests` handles a hub-only key by reading it through `keyOn`, so a hub-only key is no defect.
The assertion that every key is task-settable would fail on such a correct spec change, and it carries the test's name.

## Rejected

- Dead-driver chase line naming `lym batten run <slug>`: the role's own run-loop text (`contracts/orchrole/orch-role.md:85`) and the dobby's resume way forward (`internal/loomcli/resume.go:284`) name the same verb, so it is no invented rule.
- Releasing notes dropping the bench-cap, profile, outside-lym-wait and no-proposal rules: `.claude/skills/board-policy/SKILL.md` Tasks states each of them for the orch under full autonomy, as the Goal asks.
- Dropped cross-hub and cross-machine stamp paragraphs: `shuttleengine.CreelTrustSentence`, wired into both engines' launch manifests, carries each stamp's meaning, and the role keeps the `creel.trusted_hubs` line.
- Triage settings moved to `role-triage.md` without the `full` clause on `beam.triage_types`: `role-triage.md` already says a line stamped `full` also covers bug, enhancement and feature notes.
- `keyOn`'s handling of a string or nil value, and the fail-open read error: the code-correctness lens ran each case, and each matches the doc comment.
