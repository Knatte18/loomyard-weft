# Keep nothing twice across a compact, and call the orch file the handoff

`compact-keeps-nothing-twice` · Task · enhancement, orch, stencil · running · Code-Burler-Review

## Why

Before each compact the orch writes a handoff, and after it the orch reads that handoff and its role file again.
The text typed after `/compact` asks for much of the same once more, and says nothing about what to leave out.
Claude Code adds that text to its own fixed form, which has a section for every user message.
Each compact therefore copies all of the operator's old messages and every rule forward from the one before.

Measured on loomyard's orch session, 2026-12-23: the compact text was 64,000 characters, about 23,000 tokens.
The operator's messages took 32,500 characters of it, and the request and its rules 18,000.

## Wanted (operator, 2026-12-23)

Nothing is kept twice across a compact, and the file is called the handoff everywhere.

1. Rewrite the focus text in `contracts/stencils/orch/orch-template-compact.md`, still rendered to one line.
   It asks the compact text to:
   - carry the operator's messages since the previous compact only, and list no older ones;
   - carry each instruction of the operator that still holds and stands in no file, as one short line;
   - carry the decisions and work half done that the handoff does not hold;
   - leave out what the handoff, the role file, heddle's rules, the board or a `lym` command gives,
     runs with their state and `lym reed attach` command included.
2. Make sure that what the old focus text kept has one home:
   open stop-investigation forks, questions waiting on the operator, the agreed next step and work half done stand in the handoff.
   Change `contracts/stencils/orch/orch-template-note.md` only where one of these is missing.
3. Call the file the handoff in every text lym ships, in place of "orch note":
   the orch role and its side files, the orch stencils, and the `ly:distill` and `ly:refresh` skills.
   The template's heading becomes `# Handoff`.
   Add the term to `internal/heddleengine/glossary.md`, with "orch note" as the word it rules out.
   Leave file names, Go identifiers and the reports under `docs/research/` as they are.
4. Correct the `cycle_mode` comment in `internal/orchengine/template.yaml`:
   it says `compact` writes no handoff file, but the watcher asks for one.
   Check the watcher's code first and write what it does.

## Limits

This is a change of texts.
Add no config key, no new command and no new test; update an existing test only where it pins a changed text.
Whether Claude Code follows the new focus text shows at the first compacts after a deploy, which the orch checks.
