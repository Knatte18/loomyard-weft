# Give agents their output paths from `lym loom output-paths`

An agent got the absolute paths of its output files once, in its start prompt.
After a context cycle it carried them in its own handoff, sometimes shortened to relative paths,
and a later session in another directory wrote the file in the wrong place.
The agent can now ask for the paths right before it writes.

- `lym loom output-paths` prints the output files of the caller's run, by name, as absolute paths.
  It answers from any directory of the worktree or its records sibling, above a subdirectory anchor too.
- Both engines' `edit-directive` blocks tell an agent to take an output path from the verb right before writing,
  and never to copy one into a handoff, note or context summary.
- The darn writer's stencil names the verb where it writes the change description.
  The orch role and the orch note template keep output paths out of the orch's handoff and note.

## Design decisions

- The output-path rule is stated in the edit directive rather than beside each output path in each stencil.
  The orch stencils do not get the directive, so they carry their own line.
- The verb reads the shuttle run records.
  A caller in a strand gets the newest record of its strand name.
  A caller no record names gets the running runs of the newest shed step.
- A named strand with no readable record of its own is refused while any record does not read,
  instead of being given other agents' files.
  Two limits follow: an older readable record of the same strand answers for an unreadable newer one,
  and a strand with no record at all is also refused while any record is unreadable.
- A file the run record does not list, such as a friction note, is found through `prompt_path`.
  A start now keeps its prompt in `start-prompt.md` in the run directory;
  `prompt_path` falls back to `prompt.md` for a run without that file.
- `lymcwd.ResolveInside` is new and accepts any directory of the worktree.
  It is meant only for verbs that read lym's records and take no path from the caller.
- The read-only shell guard now lets `lym loom output-paths` through.

## To check by hand

- A resumed driver must write its stop report to the path on the latest resume line,
  but the verb and `prompt_path` still give the launch's path.
  The `## Resume` section of `contracts/stencils/shed/shed-template-driver.md` says the resume line's path wins;
  the run record is not updated, because the run is judged finished by whether its recorded output files exist.
- A relaunch overwrites `prompt.md` with a one-line continue or re-prompt text.
  Check that `start-prompt.md`, which `internal/shuttleengine/startprompt.go` writes, survives a relaunch
  and is what `prompt_path` names; no test relaunches a run and then reads it.
- A webster implementer fork runs in Master's session, so the verb prints Master's `outcome.yaml` and `summary.md`,
  which the fork must never write.
  The added wording in `contracts/stencils/webster/webster-prefix-fork.md` tells it not to;
  webster's run-exit audit still reports a fork's write to either file, but only after the write.
- The help text of `output-paths` says it changes nothing,
  but its pre-run in `internal/loomcli/cli.go` can reconcile the hub's config after a binary change.
- Run `lym loom output-paths` from an installed build inside a live agent's strand;
  its test drives the command in-process.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
