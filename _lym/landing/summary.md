# Give forks their role's cache lifetime, so the first fork hits the cache

A fork of a lym-spawned Claude session asked for a one-hour prompt cache whatever its parent's lifetime was.
A request that asks for one hour does not read a cache entry written at five minutes,
so under a five-minute parent the first fork of every fan wrote the parent's whole context again.
The research report `docs/research/tokens/fork-cache-miss-2026-12-09/report.md` (section 4) puts that at about $678 a week, 12 % of spend.

## What changes

- The launch, resume and open lines set `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` to the role's own main-conversation TTL,
  the value `CLAUDE_CODE_PROMPT_CACHE_TTL` gets (`claude.prompt_cache_ttl_roles`, else `claude.prompt_cache_ttl`).
  The constant `subagentPromptCacheTTL` in `internal/shuttleengine/claudeengine/command.go` is gone.
  Roles on one hour, such as `webster` and `orch`, keep one-hour forks.
- The one-hour fork cache existed so a fork's foreground `lym gate test` is not moved to the background after 180 seconds.
  A role under one hour now loses that exemption, so its appended system prompt gains a rule, `subagentGateRule` in `subagents.go`:
  every `lym gate test` and `lym gate card-verify` call runs in the main conversation,
  a subagent's brief tells it to run none, and a fork runs none and leaves its gate calls to the session that spawned it.
  A role on one hour gets no such rule.
  `subagentPassage` takes the TTL and joins the rule to the effort and skills text it already wrote.
- An opened session (`OpenLaunch`) now writes the rule into its append-system-prompt file when its TTL is under an hour.
  An opened session in a hub with no board carries no appended prompt and gets no rule.
- The darn writer's Step 4 stencil (`darn-fragment-make-change.md`) no longer tells the writer's subagents to run the gate.
  The writer runs it after each commit's last edit, and subagents are told to run none.
  The comments in `contracts/stencils/stencils.go` and `internal/darnengine/spec.go` follow.
- Docs and comments updated to match: `subagentPromptCacheTTLEnvKey`, the claude engine's `doc.go`,
  the `keep_warm_cap` comment in `template.yaml` and `docs/overview.md`.
- The fork-cache-miss study is marked `acted-on` in its preamble and in `docs/research/README.md`.

## Design decisions

- Keeping gate calls out of forks was chosen over moving the five-minute roles to one hour.
  The report names `weaver`, `code-burler-review`, `code-burler-fix` and `darn`'s subagents as the five-minute roles whose forks ran gates.
  Moving a role's main conversation to one hour would raise its cache-write price for the whole conversation;
  the gate rule adds one passage to the appended prompt.
- `claude.keep_warm_cap` (template 250s) is unchanged.
  It stays below each role's cache lifetime, and the five-minute roles are now told to run no gate call in a fork.
  Nothing in the code stops a fork from running one: the rule is a prompt instruction, as is the stencil line.
  The `template.yaml` comment says the same, but its wording ("keeps its gate calls out of its forks") reads stronger than the code supports.
- `oneHourPromptCacheTTL` names the one-hour value in `validPromptCacheTTLs` and in the checks that decide whether the gate rule applies.

## To check by hand

- The change adds and updates tests, and none was run for this description; it has no figures from a run.
  The tests pin:
  - the gate rule in the appended prompt of a five-minute role, and its absence for a one-hour role (`subagents_test.go`, `prepare_test.go`);
  - the open-session append file, with the rule at under one hour and without it at one hour (`command_test.go`, `settings_test.go`);
  - the subagent TTL on the launch, resume and open lines equal to the main TTL (`command_test.go`);
  - the darn writer stencil line telling subagents to run no gate (`internal/darnengine/spec_test.go`).
  Run the `claudeengine` and `darnengine` packages' tests.
- Start a session on a five-minute role and read its `append-system-prompt.txt`: it should hold the gate rule.
  Do the same for a one-hour role (`webster`, `orch`): it should hold none.
- Compare the cache-write tokens of the first fork of a fan under a five-minute parent
  with the before and after figures in section 2 ("The lifetime switch, before and after") and the cost in section 3 of the study report.
  The saving is estimated from the report and has no before and after figures from this code.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
