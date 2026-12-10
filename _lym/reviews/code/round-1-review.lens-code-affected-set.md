```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what reads or describes it and report any member the diff leaves wrong.

**Per change, the affected set:**

1. **`writeStatusLineSettings` renamed to `writeStandaloneOpenSettings`, and the standalone open now always writes a settings file holding env plus an optional status line.**
   - Caller `OpenLaunch` (command.go): covered.
   - Its own doc comment, and the open doc on `OpenLaunch`: covered.
   - Old name: no reference left anywhere (grep).
   - `TestOpenLaunch` status-line key count: covered (1 to 2).
   - `doc.go:540`, "An engine told no board directory writes a settings.json holding the status line alone.": **not covered**.
   - `doc.go:564`, "An opened session outside a hub gets no scope; its settings hold the status line alone.": **not covered**.
2. **`scope.Env` now holds both TTL keys plus the subagent effort, in `Prepare` and in the in-hub `OpenLaunch`.**
   - `sessionScope.Env` field comment (scope.go): still accurate ("such as").
   - `scopeSettingsKeys` in scope_test.go:19 already allows `env`, so the open-settings key check at command_test.go:815 holds.
   - `subagents_test.go` env assertion: covered.
   - `heddleengine` derived env: writes `.claude/settings.local.json` (target.go:39) and carries no TTL key, so it is unaffected.
   - Package doc at doc.go:325–328: covered.
3. **`promptCacheTTLEnvKey` comment drops the claim that the variable "outranks every Claude Code control … but FORCE_PROMPT_CACHING_5M".**
   - No other site repeats the claim (grep for `FORCE_PROMPT_CACHING`): covered.
4. **New `promptCacheTTLEnv`.** Called only from `Prepare` and `OpenLaunch`: covered.
5. **`wantSpawnSiteCount` 15 to 16.** The new smoke test is one more spawn site, and the bump is in its own follow-up commit: covered.
6. **Study status and outcome.**
   - Report preamble and README index entry agree, and the acted-on outcome does not open with a status word, as `pattern/PATTERN-research-preamble.md` asks: covered.
7. **PATTERN declared changes.** None are declared, so there is nothing to land.
8. **Commit messages.**
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed: the changed asserts tighten.
   - `Root-Cause:` is present on 1a3b6365 and names the defect.
   - Subject style is covered in finding 2.

**Findings:**

1. **MEDIUM, consistency.** `internal/shuttleengine/claudeengine/doc.go:540` and `:564`. The package doc still says an opened session outside a hub gets a settings.json "holding the status line alone" and "its settings hold the status line alone". After the diff that file always holds the TTL `env` block, and the status line only when the lym binary resolves (command.go `OpenLaunch` doc and `writeStandaloneOpenSettings`). Evidence: doc.go:540, doc.go:564, against command.go:242–244 of the read output (`writeStandaloneOpenSettings` body).
2. **LOW, consistency.** Commit 64a578d8, subject "fix: count the cache-lifetime smoke test's spawn site in the model-pin guard". It uses a `fix:` prefix, while none of the 40 commits before the base does (`git log --format=%s -40 1fd1e575`); the repository's subjects are plain imperative sentences. No written rule was found that requires the plain style, so this is an inferred convention. Evidence: `git log` output of the range and of the base history.

**Tool calls:**
- grep across the repo for the old function name and the stale claims ("status line alone", `FORCE_PROMPT_CACHING`), plus a read of doc.go's TTL lines: the manifest did not cover doc.go's open-launch and scope sections.
- Read of doc.go:312–335 and 530–570 and command_test.go:790–830: confirms the stale wording and the open-settings key check, which the manifest lacked.
- grep of tests for env assertions, plus commit-subject history: to find every test that asserts the env block and the repository's commit-subject convention.
- Read of heddleengine's derived settings env and `ClaudeSettingsFile`: to rule out a project-settings writer that sets the TTL.

I created no throwaway repository.
