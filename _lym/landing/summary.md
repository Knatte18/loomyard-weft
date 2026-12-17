# Agents take their output paths from lym, never from memory or a handoff

An agent got the absolute paths of its output files once, in the prompt it started with.
When its context cycled it carried those paths in its own words, sometimes shortened to relative ones,
and a later session in another directory then wrote the file in the wrong place.
The run's record already held every path; nothing let the agent read it back.

## What changes

- `lym loom output-paths` prints the output files of the caller's run, each by file name with its absolute path.
  Each entry also names the run's strand and, as `prompt_path`, the prompt file the agent started with.
- The edit directive, which every spawned role's opening stencil renders, gains an "Output files" part in both engine copies.
  The agent runs the verb right before it writes, and copies no output path into a handoff, a note or a context summary.
- The darn writer's stencil names the verb where it asks for the change description.
- The orch note template says the path of an output file stays out of the note, and names the verb.

## Design decisions

- **The paths come from the shuttle run record.**
  `shuttleengine.ReadRunOutputs` reads the `outputFiles` the run was started with, which its completion check polls too,
  so the verb derives no path of its own and covers every row and every seat of a row.
- **The caller's strand name picks the run.**
  A row can have several agents at once, each with its own files.
  An agent reads its own run, whatever the record's outcome.
  A caller no record names, such as a person in a shell, gets every running agent of the newest step.
- **The verb answers from any directory of the worktree.**
  `lymcwd.ResolveInside` is new: it accepts a directory above or beside a subdirectory anchor, where `ResolveWithin` refuses.
  It is for verbs that only read lym's records and take no path from the caller.
- **The verb arms no loom run**, so it also answers for agents started in a worktree that holds no loom seed.
- **The rule stands once per engine, in the edit directive**, rather than beside each path in each stencil.
  An existing test already fails when a role's opening stencil does not render that directive.
- **Files outside a run's declared outputs are not listed**, such as a friction note, a stop marker or a lens report.
  For those the directive sends the agent back to the prompt file the verb names.

## Tests

- The wiring family's pair-hub test gains a step over a hub anchored at a subdirectory.
  It runs the verb from the anchor, below it, above it, beside it and in the records sibling,
  as a step's agent, as an agent no step started, and in a worktree with no run.
- `TestResolveWithin` also asserts `ResolveInside` on each of its directories.
- `TestStencils_NameGoValues` asserts that both directive copies, the darn writer's stencil and the orch note name the verb,
  from the Go constant that declares it.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
