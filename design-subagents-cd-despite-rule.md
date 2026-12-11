# Agents and read-only subagents cd away from the worktree root despite the no-cd rule

`subagents-cd-despite-rule` · Task · enhancement, shuttle, stencil · starting · Worktree-Create

Imported from [issue #438](https://github.com/Knatte18/loomyard/issues/438).

## What happened

During a Darn-Write row, the agent ran a Bash call that listed the file sizes of `internal/loomcli` and began with a `cd` into that directory.
The session's working directory moved, and a second `cd` back to the worktree root restored it.
Nothing was written in between.
Two of its read-only subagents made the same slip in their first listing call.

## Why it is abnormal

Sessions are told not to `cd`, and a moved working directory can send later relative paths to the wrong place.
The same slip in the agent and in two subagents suggests the rule does not reach them reliably.

## What to do

Consider stating the no-`cd` rule in the brief that read-only subagents get, with the alternative: an absolute path, `git -C <dir>` or `env -C <dir>`.
The note does not show whether those subagents' briefs already carried the rule, so check that first.

Provenance: task `bug-hunt-runs`, note `Darn-Write.md`.
