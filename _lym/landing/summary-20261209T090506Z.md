# Give forks their role's prompt-cache lifetime

Every Claude launch, resume and open line set `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` to a constant `1h`,
while the main conversation of every run role but `webster` and `orch` asks for `5m`.
A request that asks for one hour does not read a cache entry written at five minutes,
so the first fork of every fan wrote its parent's whole context again.
`docs/research/tokens/fork-cache-miss-2026-12-09/report.md` measures this at about $678 a week, 12% of spend, and section 4 names this fix.

## What changes

- `internal/shuttleengine/claudeengine/command.go`: the launch, resume and open lines set the subagent TTL to the role's resolved main-conversation TTL,
  the value `CLAUDE_CODE_PROMPT_CACHE_TTL` gets from `claude.prompt_cache_ttl_roles`, else `claude.prompt_cache_ttl`.
  The constant `subagentPromptCacheTTL` is gone; a new `oneHourPromptCacheTTL` names the one TTL under which forks keep the foreground exemption.
- `internal/shuttleengine/claudeengine/subagents.go`: the one-hour lifetime existed so that a fork's foreground `lym gate test` was not moved to the background after 180 seconds.
  For a role under one hour, the appended subagent passage now adds a rule:
  every `lym gate test` and `lym gate card-verify` call runs in the main conversation,
  a subagent's brief tells it to run none, and a fork runs none.
  This covers the five-minute roles whose forks ran gates in the study, `weaver`, `code-burler-review` and `code-burler-fix`, without naming them.
  Roles on one hour get no such rule, and their forks keep one-hour caches.
  The rule is emitted even when agents.yaml names no effort for the role.
- `contracts/stencils/darn/darn-fragment-make-change.md`: the darn writer without a cold fixer used to hand each subagent the gate rule for its own package.
  Now its subagents run no gate, and the writer's gate run after each commit tests their packages.
  The gated variant already told subagents to run none.
- Docs: the comments on `subagentPromptCacheTTLEnvKey`, `buildLaunchCmd` and `OpenLaunch`, the claude engine's `doc.go` passages on the variable and on the appended prompt,
  the `claude.keep_warm_cap` comment in `template.yaml`, `internal/darnengine/spec.go`'s `DarnTable` comment,
  and the study's preamble and research index entry, now `acted-on`.

## Design decisions

- The rule is keyed to the resolved TTL, not to a list of roles, so a role an operator moves to one hour regains gate-running forks and a new five-minute role is covered with no change.
- The narrower choice from the study is taken for every five-minute role: gate calls stay out of forks.
  No role's main conversation moves to one hour, which the study priced at about $914 a week more.
- `claude.keep_warm_cap` needed no code change: `ValidateKeepWarm` already checks each role's cap against that role's own lifetime,
  and the template's 250s sits below the five-minute default.
  Only its comment, which said forks run under one hour, was stale.

## Tests

- `command_test.go`: the shared env leads now expect the subagent TTL at `5m` beside the `5m` main TTL;
  the one-hour rows expect `1h` for both, and the open-launch check expects the role's TTL in both exports.
- `subagents_test.go`: `TestPrepare_TellsTheSessionWhatItsSubagentsGet` asserts the gate rule on a five-minute role and its absence on `webster`, mapped to one hour in the template.
- `internal/darnengine/spec_test.go`: the ungated prompt's pinned subagent sentence follows the new wording.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
