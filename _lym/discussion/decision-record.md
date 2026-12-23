## Goal

```markdown
Three small changes to the windows and the environment of the sessions lym starts.

# A terminal left on the empty shell

## What was seen

Every reed session has a permanent shell window.
`lym shuttle run --focus=false` starts an agent in a window of its own and leaves the viewer on the empty shell.
When an agent's window closes, the viewer falls back to that shell too.

On 2026-12-22 the four bench pairs each opened a desktop terminal that showed only an empty shell while their agents worked.
The operator took the agents for not started.
`lym reed follow` on each session brought the agents into view.

## Idea

A terminal attached to a session does not stay on the empty shell window while the session has a live agent.
`--focus=false` keeps its purpose, which is not to pull the viewer away from another agent they are watching:
it moves the viewer only when they stand on the untouched shell window.
A viewer who typed in the shell stays there.

# The window of a paused run after a restart

## What was seen

After a machine restart, a paused or held run has no reed session, so it has no window.
On 2026-12-22 six held runs in the loomyard hub were invisible to the operator, who asked where they were.
`lym tender status` lists them only as skipped, with "no reed session".

## Idea

When the hub starts, each paused or held run gets its reed session and window back.
The window is marked as paused and shows the reason of the hold.
No agent is started, and nothing calls a model, before `lym tender resume` lifts the pause.

# Scribe's reminder switch

## What was seen

Lym uses scribe, and scribe must know nothing of lym.
Scribe's `SessionStart` hook breaks that: it asks a session to load `scribe:conversation` and `scribe:prose`,
and stays silent when `LYM_STRAND_NAME` is set, because lym sends a skill-load turn of its own.
The operator called this the wrong way round on 2026-12-22.

## Idea

Scribe gets a switch of its own, the environment variable `SCRIBE_NO_SESSION_REMINDER`, which any launcher may set.
Lym sets it to `1` in the environment of every Claude session it launches or resumes, beside the variables it already exports there.
Scribe's hook then reads its own variable alone.

Dropping the check with nothing in its place would be worse:
every launched session would be told to load both skills on top of its own list, after each compact too,
also a role whose list leaves `scribe:conversation` out, such as `ahead-check`.

Scribe changes its hook and README only after lym's part is deployed, or launched sessions load the skills twice until then.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c08fad -->
- Ruled by arbiter on 2026-12-23, on finding F5, at round 1 at Code-Bouncer of run session-windows-and-env: Accept the exception and change no code: the operator's own session, started by \`lym claude run\` or \`lym claude login\`, gets no skill list from lym and keeps scribe's reminder; the fixer only corrects the scribe section of \`_lym/landing/summary.md\`, its heading sentence included, to name those two verbs as left out and why.
<!-- /lym:ruling arbiter-r1-c08fad -->
