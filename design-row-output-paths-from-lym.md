# Agents get their output paths from lym, never from memory or a handoff

`row-output-paths-from-lym` · Task · bug, stencil, loom, darn, cli · running · Code-Burler-Review

## Problem

A row's stencil hands its agent the absolute paths of its output files once, at the start of the session.
An agent that cycles its context carries those paths in its own handoff,
where it may shorten them to relative paths;
a later session in another directory then writes the file in the wrong place.
lym knows each output path; the agent should never have to remember one.

## Change

- A `lym loom` verb prints the current row's output files as absolute paths, by name,
  for the run of the worktree the caller stands in, from any directory inside it.
- Every stencil that names an output path tells the agent to get it from that verb right before it writes,
  and never to copy an output path into a handoff or note.
- The stencil an agent follows to write its own handoff says output paths stay out of it, and names the verb instead.
- The darn writer's change description is the first case;
  every row whose agent writes an output file follows the same rule.

## Tests

Extend the existing loomcli verb tests with the new verb in a hub whose anchor is a subdirectory,
and the stencil tests that check stencil text; no new test file.
