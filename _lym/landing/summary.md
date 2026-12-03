# Deny Claude subagent worktrees and skip them in the orphan scan

A Claude Code subagent launched with the Agent tool's `isolation: "worktree"` gets a locked git worktree
under the session's `.claude/worktrees/`, on a branch `worktree-agent-<id>`.
Such worktrees made in the prime caused three failures:
a deploy refused the prime as dirty (`?? .claude/`);
the dobby flagged each one as an orphan pair and scheduled its teardown;
and tests that walk the prime's tree read the worktrees' copies of the code as part of the repository.

The change leaves fabric untouched.

## What changes

- **Claude sessions lym launches cannot request such a worktree through an `Agent` call's `isolation` parameter.**
  Every settings document the Claude engine writes, in every run mode and with no switch,
  carries a `PreToolUse` hook matching `Agent`.
  It denies a call whose input sets `isolation: "worktree"` and tells the model to call again without the parameter,
  so the subagent works in the session's own worktree.
  Every other Agent call runs, forks included.
- **The launch manifest lists the deny** as the guard `agent-worktree-deny`, keyed to the Claude engine.
  `pattern/PATTERN-engine-parity.md` records that the engine-parity comparison lists this item and never compares it.
- **The dobby's orphan scan skips these worktrees.**
  `battencli.DobbyOrphans` leaves out every worktree directly under a `.claude/worktrees/` directory,
  so one made by hand is never torn down as a pair.
- **Docs:** `docs/overview.md` states both rules where it describes the Claude engine's guardrails.
  The `dobbyengine` and `claudeengine` package docs, the `shuttleengine.Spec.Interactive` doc
  and the refusal text for the retired `deny_agent_tool` key are updated to match.

## Design decisions

- The hook greps the raw payload for `"isolation": "worktree"`.
  A prompt that quotes that text carries it with escaped quotes in the JSON, so it is not denied.
- The deny adds no system-prompt notice; the model learns of it from the refusal.
- The orphan scan matches on where the worktree stands, not on its branch name.
- The change covers only the deny and the orphan scan.
  The hook sees only an `Agent` call whose input sets the field.
  A worktree made another way is not denied,
  for example through an agent definition whose frontmatter sets `isolation: worktree`,
  through a worktree tool other than `Agent`, by hand, or by a session lym did not launch.
  Such a worktree can still leave the prime reading as dirty and be read by tests that walk its tree.

## To check by hand

- The deny has not been shown to fire in a live Claude session:
  `TestStandingDenies_RenderedCommandsGrepThePayload` runs the hook command under `sh` against constructed payloads.
  In a session lym launched, ask for a subagent with `isolation: "worktree"`;
  expect a refusal and no new entry in `git worktree list`.

## Merge danger

**Door:** two-way
**Blast radius:** hub
