```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced its readers, writers, tests and docs, and checked whether the diff left any of them wrong.

**List, per change:**

1. **`ScopeConfig.AgentsOff` and the `claude.session_scope.agents_off` key**
   - Readers: `resolveSessionScope` via `sessionScopeFor` (`claudeengine.go:319`, `command.go:535`, `usersetup.go:107`) and `config_test.go:80`. Covered.
   - Config reach: a hub base is sparse over the template (`configengine/doc.go:57`), so a hub without the key, such as `_bolt/_lym/config/claude.yaml`, gets the template's list. Covered.
   - The parent `sessionScopeKey` is `CategoryNone` (`config.go:85`), so the local layer may set the key. Covered.
   - The key is named in full in `doc.go`, `docs/overview.md`, the report and `template.yaml`, as `PATTERN-config-key-names` asks. Covered.
2. **The scope document gains `includeGitInstructions` and `permissions.deny`**
   - Embedders: `settingsDoc` and `openSettingsDoc` (`settings.go:238`, `271`). Neither has a `permissions` key of its own, so nothing collides. Covered.
   - `addStatusLine` keeps every key. Covered.
   - The worktree's own deny list comes from heddle's `settings.local.json` entries (`heddleengine/settings_test.go:109`). It is a separate layer, and the change leaves it alone. Covered.
   - Engine parity: `PATTERN-engine-parity` lists settings items and never compares them (`pattern/PATTERN-engine-parity.md:16-17`). Covered.
   - `scope_test.go`'s `scopeSettingsKeys` and both scope tests are updated. Covered.
   - `settings.go:8-9` file header is **not covered** (finding 1).
   - `settings_test.go:44-54` `TestBuildSettings_LeavesWorktreeSettingsOut` is **not covered** (finding 2).
   - `doc.go:558` and `docs/overview.md:802` are partly covered (finding 3).
3. **Agent types denied to every non-orch session**
   - Stencils that spawn agents name only `general-purpose` (`assist-fan.md:6`, `darn-subagents.md:6`, `subagent-lookups.md:6`) and `fork` (`fork-spawn.md:6`). Go code names only `forkSubagentType` (`background.go:32`, `audit.go:325`) and `websterengine/doc.go:3`. None of these types is in the list. Covered.
   - The heddle `lym-session-scope` entry (`heddleengine/shipped.json:64`) holds no `permissions`, so it is unaffected. Covered.
4. **Study preamble and `docs/research/README.md` entry**
   - Both updated together, as `PATTERN-research-preamble` asks. Covered.
   - The rank table's "untested" risk cells and the Not covered line (`report.md:254`, `260`, `290`) record the measurement run. They fall under the prose rule's measurement-report exception, so they are not wrong.
5. **Commit messages**
   - The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers.
   - The fasit asks for no bug fix, and commit `27ec0607c` only adjusts a test assertion to the new behaviour. No finding.
   - No PATTERN changes are declared, and none were needed.

**Findings:**

1. **LOW, consistency.** Location: `internal/shuttleengine/claudeengine/settings.go:8-9`. The file header says the one Agent-tool deny is the worktree-isolation deny and "every other Agent call runs". Every non-orch session's settings document now also denies `Agent(<type>)` for each type in `claude.session_scope.agents_off`, so the header is stale. Evidence: `settings.go:8-9` against `scope.go:131-137` in the diff.
2. **LOW, consistency.** Location: `internal/shuttleengine/claudeengine/settings_test.go:44-54`.
   - `TestBuildSettings_LeavesWorktreeSettingsOut` states that a session's document holds none of the worktree-wide keys, `permissions` among them, "in every run mode".
   - Under the enabled scope, which the template ships, a non-orch run's document now carries `permissions`.
   - The test still passes only because it calls `buildSettings` with an empty `sessionScope{}` (line 72). Its stated invariant is now false for real runs.
   - The fix is to drop `permissions` from `worktreeKeys`, or to restate the doc comment as holding only for a document with no scope.
   - Evidence: `settings_test.go:44-46`, `:54`, `:72`.
3. **NIT, consistency.** Location: `internal/shuttleengine/claudeengine/doc.go:558`. The package doc now says the non-orch scope "denies each type of `claude.session_scope.agents_off`". The unchanged next sentence says "The scope denies no tool". Together they read as a contradiction unless the reader knows an agent type is not a tool. `scope.go`'s new wording, "The Agent tool itself stays", is clearer and could replace it. `docs/overview.md:802` ("no document denies a tool to one role") has the same tension, now that the orch and other roles get different denies. Evidence: `doc.go:555-558`, `docs/overview.md:801-802`.

I created no throwaway repositories.

Tool calls:
- grep of `docs/`, `pattern/`, `contracts/` and `internal/` for other descriptions of the session scope: the manifest held only the docs the diff touched.
- grep for the heddle `lym-session-scope` entry, heddle's permissions handling and the parity pattern: the manifest lacked heddle's shipped entry and the parity background.
- read of `heddleengine/shipped.json` and `pattern/PATTERN-engine-parity.md` lines 15-45: needed to check whether settings items are compared across engines and whether the heddle entry carries permissions.
