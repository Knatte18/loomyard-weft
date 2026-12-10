---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttlecli/smoke_cachettl_test.go:43
    summary: The live check never shows that the 5m project-settings layer was in effect, so it would also pass on the code before the change if Claude Code did not apply that file, since the pane line already exports 1h for webster.
    fix: "In TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers, add a control proving the project settings layer is read. Put a third key in the project settings env, a probe variable such as LYM_CACHETTL_PROBE set to a fixed literal like project-layer-read, next to the two 5m TTL keys. Change the prompt so the agent runs `printenv LYM_CACHETTL_PROBE` and writes its output to the output file, in place of DONE. After w.finishDone(), read the output file and t.Fatalf unless its trimmed content equals the literal. Keep the transcript assertion as it is. Unverified: that Claude Code passes a project settings env var into the Bash tool's environment in this forged hub. That is the fact the control checks, so a failing control there shows the 5m layer was never in effect and the test proves nothing."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/doc.go:540
    summary: The package doc still says an opened session outside a hub gets a settings.json holding the status line alone (doc.go:540 and doc.go:564), but writeStandaloneOpenSettings now always writes the TTL env block and adds the status line only when the lym binary resolves.
    fix: "In internal/shuttleengine/claudeengine/doc.go, replace line 540 with: `// An engine told no board directory writes a settings.json holding the prompt-cache TTL env and, when the lym binary resolves, the status line.`. Replace line 564 with: `// An opened session outside a hub gets no scope; its settings hold the prompt-cache TTL env and the status line alone.`."
---

### [MEDIUM] The live TTL check has no control that the lower settings layer applied

**Location:** `internal/shuttlecli/smoke_cachettl_test.go:43`

**Issue:** The test writes `5m` for both TTL variables into `hub.prime/.claude/settings.json` (lines 46–53), then requires every transcript request to ask for `1h` (line 86).
The webster launch line also exports `1h` through `buildLaunchCmd` (`command.go` `sh.WithEnv(promptCacheTTLEnvKey, …)`).
If Claude Code did not apply that project file in the forged hub, for example because the workspace is untrusted or the session's cwd differs, every request would ask for `1h` on the old code as well.
The change description says the test ran once against this change and passed, and names no failing run before it.
So nothing shows the test can fail, and the record's live proof that a `5m` lower layer no longer wins rests on an assumption the test never checks.
The empty-transcript case is covered: an empty `asked` map fails `len(asked) != 1`.

### [MEDIUM] Package doc still describes the outside-hub open settings as status line only

**Location:** `internal/shuttleengine/claudeengine/doc.go:540`

**Issue:** `doc.go:540` reads "An engine told no board directory writes a settings.json holding the status line alone."
`doc.go:564` reads "An opened session outside a hub gets no scope; its settings hold the status line alone."
After the diff, `OpenLaunch` always calls `writeStandaloneOpenSettings`.
That function writes the `env` block from `promptCacheTTLEnv`, and adds the status line only when `statusLine` is non-empty.
The diff updated the `OpenLaunch` doc comment and the TTL paragraph of `doc.go`, but missed these two lines.

## Rejected

- Scope lens LOW: the check uses project settings instead of user settings. This is not a defect. Claude Code merges `env` across settings layers with user below project below the `--settings` flag, so beating a project `5m` implies beating a user `5m`. The test's doc comment states this. F1 covers the real weakness, that the test never shows the lower layer applied.
- Scope LOW: a permanent smoke test where the record asks for one check. Not a defect. `PATTERN-test-speed` allows a case its own test when it broke before, and this one did: the orch ran on five minutes for weeks. The live check has to run somewhere, and a tier-3 test is that place. The `wantSpawnSiteCount` bump is the forced follow-on.
- Affected-set LOW: the `fix:` subject prefix on 64a578d8. No written rule forbids it, and fixing it would need a history rewrite of a pushed commit, which a lym session may not do. So the review cannot ask for it.
- Focus item on the `promptCacheTTLEnvKey` comment: not a defect. The scrubbed reed env is still the true reason the variable rides the pane line rather than the server env. The new sentence correctly says the settings env outranks it. `doc.go` and the `Prepare` and `OpenLaunch` comments agree with each other and with the code.
- Focus item on docs outcome claims: they hold. The template's `prompt_cache_ttl` is `5m`, with `orch: 1h` and `webster: 1h` in `prompt_cache_ttl_roles` (driver explicitly `5m`). `acted-on` follows `PATTERN-research-preamble`, since the diff acts on the study, and the index entry and the preamble agree. The outcome reports the code change. It makes no measured claim that the live check must back.
- Focus item on coverage: covered. Run launch and resume share `Prepare`'s `settingsPath`, and both open branches now put the TTL env in the file both lines name. The operator's own `lym claude` session (`operatorStatusLineArgs`) is no role lym assigns a TTL, and its line never exported one, so it is outside the entry's scope.
- Focus item on env merge order: correct. `promptCacheTTLEnv` and `subagentEffortEnv` share no key. `resolveSessionScope` never sets `Env`. `addStatusLine` and `addReadOnlyEditDeny` keep every key, so nothing after `buildSettings` drops the TTL.
- Focus item on test assertions: correct. `TestOpenLaunch`'s key count of 2 is the `env` plus `statusLine`. `subagents_test.go`'s exact map comparison fails on the old effort-only env. Both still test what their names say.
