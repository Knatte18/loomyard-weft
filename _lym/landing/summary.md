# Keep nothing twice across an orch compact, and say handoff

Before each compact the orch writes a file with its work half done, and after the compact it reads that file and its role file again.
The focus text typed after `/compact` asked for much of the same once more and named nothing to leave out,
so every compact carried all of the operator's old messages and the standing rules forward from the one before.

What changes:

- The focus text in `orch-template-compact.md` asks for the operator's messages since the previous compact only,
  each instruction that still holds and stands in no file as one short line,
  and the decisions and half-done work the handoff does not hold.
  It tells the compact to leave out what the handoff, the role file, heddle's rules, the board or a `lym` command gives,
  runs and their attach commands included.
  It still renders to one line.
- The handoff template asks for the slug of each run whose stop an open fork investigates.
  The old focus text kept those slugs, and the template asked only for "any fork".
  Questions waiting on the operator, the agreed next step and half-done work already had a place there.
- The file is called the handoff in the orch role and its side file on stop forks, the orch stencils,
  the `ly:distill` and `ly:refresh` skills, the help of `lym orch distill` and `lym orch refresh`, and the docs.
  The glossary gains the term and rules out "orch note".
- The `cycle_mode` comment in orch's config template said that `compact` writes no handoff file.
  The watcher asks for one in both modes and points the session at it afterwards, and the comment now says so.

Design decisions:

- File names, Go identifiers, the `note_template_path` marker and the watcher's internal comments keep the word "note".
- The role also names `.scratch/handoff.md`, a file written only when the operator orders it.
  Its line now says that it is not the handoff of a context cycle, since the two would otherwise share a name.
- The focus text says that its limit on old messages also holds in a section that asks for all user messages,
  because Claude Code adds the text to a fixed form that has such a section.

To check by hand: whether Claude Code follows the new focus text shows only at the first compacts after a deploy.
Compare the size of the compact text, and its part with the operator's messages, with an earlier one.

## Merge danger

**Door:** two-way
**Blast radius:** orch
