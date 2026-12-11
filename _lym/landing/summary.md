# Tell sessions to brief each fresh subagent against `cd`

Agents are told never to `cd`, because a moved working directory can send later relative paths to the wrong place.
Read-only subagents still did it in their listing calls.
The Claude and Codex subagent passages now tell a session to write this rule into the brief of each fresh subagent:

> Never `cd`: reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>`.

The stencils that list what a subagent prompt takes from that passage now include this brief, and `docs/overview.md` says so too.

Closes #438

## Design decisions

- The rule text is stored once.
  The new `heddleengine.ShellDirectoryRule` returns the shipped `lym-shell-directory` entry without its heading, and both engines build the sentence from it.
  An override of that entry does not change what the passage says.
- The brief does not depend on an effort or on the prompt-cache TTL.
  Some launches therefore write a subagent passage where they wrote none before:
  a Codex role whose effort is unset or not listed in `codex.efforts`,
  and a Claude role with no agents effort on a one-hour TTL.
  That Codex passage also names the session's skills when it has any.
- The session is asked to copy the rule into the brief; nothing blocks a `cd`.
  Forks are not covered, and neither is a session's own `cd`.

## To check by hand

- Confirm that the no-`cd` brief reaches a session whose role has no usable effort, in `subagentPassage` of
  `internal/shuttleengine/codexengine/subagents.go` and of `internal/shuttleengine/claudeengine/subagents.go`.
- Whether a fresh subagent already receives the rule from its instruction files was not checked for either engine.
  Treat the added sentence as reinforcement, not as a proven fix.
- No live session was run to see whether subagents given the brief stop using `cd`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
