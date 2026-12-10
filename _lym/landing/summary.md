# Set each role's prompt-cache TTL in its launch settings file

The template gives `orch` and `webster` a one-hour prompt cache,
and until now their launch lines set it only through `CLAUDE_CODE_PROMPT_CACHE_TTL` in the process environment.
Claude Code applies the `env` block of the user settings over the process environment,
so a user settings file that sets the variable overrode the role's TTL:
the orch has run on five minutes since 2026-11-07,
at about $81 a week in cache rewrites after waits (`docs/research/tokens/cache-ttl-2026-12-10/report.md`).

## What changes

- `claudeengine` writes both `CLAUDE_CODE_PROMPT_CACHE_TTL` and `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` into the `env` block of the settings file each launch passes with `--settings`.
  Claude Code ranks that file above the user and project settings, so the role's TTL now wins over theirs.
- This covers every launch path: `Prepare` (run launch and resume) and both branches of `OpenLaunch`, inside a hub and outside one.
- Subagents take the main session's TTL, so a fork reads the cache its parent wrote.
- The pane-line exports stay as they are; the settings value outranks them.

## Design decisions

- `promptCacheTTLEnv` builds the two-key map.
  In `Prepare` it is merged with `subagentEffortEnv`; the two share no key.
- An open session outside a hub used to get a settings file only when the lym binary resolved, holding the status line alone.
  `writeStatusLineSettings` is renamed `writeStandaloneOpenSettings` and now always writes the file with the TTL `env` block,
  adding the status line only when the lym binary resolves.
- The package doc, the `Prepare` and `OpenLaunch` comments and the `promptCacheTTLEnvKey` comment now state the settings-file precedence.
- The research report and its index entry are marked acted-on.

## Tests

- `TestPrepare_TellsTheSessionWhatItsSubagentsGet` compares the whole settings `env` map: `5m` for default roles, `1h` for `webster`, plus the subagent effort.
- `TestOpenLaunch` checks both TTL keys in the open settings `env`, with a board and without.
- New tier-3 smoke test `TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers` launches a live `webster` session whose worktree project settings set both TTLs to `5m`.
  It requires every request in the session's transcript to ask for `1h`.
  Project settings rank above user settings, so beating a project `5m` also beats a user `5m`.
  A probe variable in the same `env` block, which the session echoes into its output file,
  shows the project settings were in effect, so the test cannot pass because Claude Code skipped that file.
  `wantSpawnSiteCount` in `modelpin_test.go` rises to 16 for the new spawn site.

## To check by hand

- Confirm the smoke test's probe assertion fails when Claude Code does not read the project settings file
  (`internal/shuttlecli/smoke_cachettl_test.go`).
- The package doc described the outside-hub open session's settings as holding the status line alone
  (`internal/shuttleengine/claudeengine/doc.go`).
  Both passages now name the TTL `env` and a conditional status line; confirm they match `writeStandaloneOpenSettings`.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
