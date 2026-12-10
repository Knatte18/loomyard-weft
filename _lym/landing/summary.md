# Set each role's prompt-cache lifetime in its launch settings

The template puts `orch` and `webster` on a one-hour prompt cache, and their launch lines export `CLAUDE_CODE_PROMPT_CACHE_TTL=1h`.
Claude Code applies the `env` block of a settings file over the process environment,
so a user settings file that sets the variable to `5m` overrode the launch line.
Under such a file the orch ran on five minutes, as `docs/research/tokens/cache-ttl-2026-12-10/report.md` found.

## What changes

- Each launch's own settings file, the one passed with `--settings`, now sets `CLAUDE_CODE_PROMPT_CACHE_TTL` and `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` to the role's resolved lifetime in its `env` block.
  Claude Code ranks that file above the user, project and local settings, so the role's lifetime wins whatever those hold.
- This covers every launch: `Prepare` merges the two variables into the env block beside the subagent fallback effort,
  and `OpenLaunch` sets them in the settings of an opened session.
- An opened session outside a hub now always writes a settings file, holding the env block and, when the lym binary resolves, the status line.
  Before, it wrote one only for the status line.
- Subagents and forks take the main conversation's lifetime through the same block, so the orch's and webster's forks read their parent's cache.
- The study's preamble and index entry record that it was acted on.

## Design decisions

- The pane-line exports of both variables stay.
  The settings `env` block outranks them, and they still cover a session whose settings file was written before this change and whose resume line is replayed verbatim.
- The live check writes `5m` into the worktree's project settings, not the user settings, so it stays hermetic on any machine.
  Claude Code ranks project settings above user settings, so a session that keeps its role's lifetime against a project value also keeps it against a user value.

## Tests

- `TestPrepare_TellsTheSessionWhatItsSubagentsGet` now compares the whole settings `env` block: `5m` for an unmapped role, `1h` for `webster`, and the subagent effort.
  It fails on the previous code, whose env block held the effort alone.
- `TestOpenLaunch` checks both variables in the settings `env` of every opened session, with a hub board and without one.
- `TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers`, a live smoke test, starts one haiku `webster` run under project settings that set both variables to `5m`.
  It reads the session's transcript and requires every request's `promptCacheRequested` to be `1h`.
  It ran once against this change and passed.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
