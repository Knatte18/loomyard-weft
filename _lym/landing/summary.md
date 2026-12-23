# Keep nothing twice across an orch compact, and call its file the handoff

Before a compact the orch writes a handoff, and afterwards it reads that file and its role file again.
The focus text typed after `/compact` asked for much of the same content once more and named nothing to leave out,
so each compact copied the operator's old messages and the rules forward from the one before.

The focus text in `orch-template-compact.md`, still one line, now asks the compact text to:

- carry only the operator's messages sent since the previous compact, also in a section that asks for all user messages;
- carry, as one short line each, the operator's instructions that still hold and stand in no file;
- carry the decisions and half-done work that the handoff does not hold;
- leave out what the handoff, the role file, heddle's rules, the board or a `lym` command gives,
  including runs with their state and `lym reed attach` command.

Open stop-investigation forks were kept by the old focus text,
so the handoff template now asks for the slug of each run whose stop an open fork investigates, under `## Doing now`.

The file is now called the handoff, not the "orch note", in the orch role and its side files, the orch stencils,
the `ly:distill` and `ly:refresh` skills, the help of `lym orch distill`, `lym orch refresh` and `lym beam start`,
`docs/overview.md` and parts of the package documentation.
The template's heading is `# Handoff`, and heddle's glossary defines the term.
File names such as `note-template.md` and Go identifiers keep "note",
and package documentation and code comments, notably in `internal/orchengine`, still say "note" in places.

The `cycle_mode` comment in the orch's `template.yaml` said `compact` writes no handoff file.
It now says that both modes write one first and read it again afterwards.

To check by hand: whether Claude Code follows the new focus text shows only at the first compacts after a deploy.

## Merge danger

**Door:** two-way
**Blast radius:** orch
