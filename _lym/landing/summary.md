# claudeengine: deny unused agent types and drop the git status block

Every Claude session launched in a hub with `claude.session_scope.enabled` on, but the orch's, now goes without two pieces of setup context its role never uses,
ranks 3 and 9 of the setup-context study (`docs/research/tokens/setup-context-2026-12-09/report.md`, section 6):

- **Rank 3:** the session's `--settings` document denies, under `permissions.deny`, one `Agent(<type>)` rule per entry of the new `claude.session_scope.agents_off` list.
  Claude Code leaves a denied type out of the Agent tool's listing, so the session no longer carries those types' descriptions.
  The shipped `template.yaml` lists `claude`, `claude-code-guide`, `Explore`, `Plan` and `statusline-setup`.
- **Rank 9:** the same document sets `includeGitInstructions` to false, so the system prompt carries no git status block.

A launch of Claude Code with both settings in a project `.claude/settings.json` confirmed both mechanisms:
the session showed no git status block, and its Agent tool listed neither `Explore` nor `Plan`.

The study's outcome preamble and its entry in `docs/research/README.md` now name ranks 3 and 9 as made.
`docs/overview.md`, the package doc in `doc.go`, the `settings.go` header and the `scope.go` doc comments describe the new scope keys.

## Design decisions

- The cuts follow the same line as auto-memory: `resolveSessionScope` applies them in its `!orch` branch,
  so the orch keeps its git status block and every agent type, and every other session loses both, opened hub sessions such as the board session included.
- The Agent tool itself stays in every session, so every agent keeps the same tool set; only its listing shrinks.
  `general-purpose` and `fork`, the types the role prompts use, are not on the list.
- `Permissions` is set only when `agents_off` is non-empty and is `omitempty`, so an empty list writes no `permissions` key.
  The `WriterWithNoAgentTypeOff` row of `TestSessionScope_WrittenSettingsPerRole` pins that.
- A hub's `claude.yaml` without `agents_off` inherits the template's list, since a hub base is sparse over the template.
- The plugins-read failure path of `sessionScopeFor` still applies both cuts, as it already did for auto-memory.

## To check by hand

- Beyond run sessions, opened hub sessions such as the board session get the git status and agent-type cuts too (`scope.go`, the `!orch` branch of `resolveSessionScope`).
  No opened session's role uses a denied agent type; confirm that wider reach is wanted.
- Launch one run session and one opened board session and confirm the system prompt has no git status block and the Agent tool lists none of the `agents_off` types; the unit tests pin only the written settings document.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
