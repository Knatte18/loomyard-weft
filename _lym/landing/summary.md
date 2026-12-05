# The orch prompt carries a core glossary; the full one prints on demand

Every orch session's system prompt carried the whole glossary, `internal/heddleengine/glossary.md`.
It had grown long, and many of its terms come up only now and then.
The prompt now carries a short core, and the full glossary is read when a session needs it.

## What changes

- `internal/heddleengine/glossary-core.md` is new.
  It holds the terms in everyday use (board, entry, task, note, project, run, recipe, row, gate, card, decision record,
  Sketch, change description, landing, autonomy and knock-off), one defining clause each with its banned words.
  Its opening keeps the rules that a ruled-out word is named and that a settled term is added to the glossary.
  It also says where the full glossary is and when to read it: before naming a term the core lacks, and when someone uses one.
- The shipped `lym-glossary` heddle entry, aimed at `orch-prompt`, now embeds the core in place of the full glossary.
  The orch prompt's glossary passage shrinks from 6078 to 2015 bytes.
- `glossary.md` stays the one full glossary with every term, unchanged bar a line pointing at the core.
  `heddleengine.Glossary()` still returns it, so the Discussion prompt keeps the full glossary.
- `lym heddle glossary` is a new verb that prints the full glossary.
  It needs no hub, so the heddle pre-run skips hub resolution for it as it does for the bare group.

## Design decisions

- The full glossary is reached through a verb rather than a file path or a skill.
  A hub's worktree need not be the repository that ships the glossary, so a path would not resolve there.
  A project skill would need a new file target, an exclude-list reinterpretation and a skill-scope exception,
  since a project skill a session does not preload is switched off.
- The core repeats its terms from the full glossary rather than the full glossary being built from the core,
  so the full glossary stays one file that reads whole.
  The core folds full autonomy's banned words into the autonomy line, so no halts or full-autonomy line is needed in the core.

## Tests

- `TestCoreGlossaryTermsAreInTheFullGlossary` requires every term the core defines to have a line in the full glossary.
- The heddle render tests expect the core as the orch prompt's glossary passage.
- The heddle CLI hub-resolution test runs `glossary` outside any hub and expects exit 0 and the full glossary.

## Docs

The `heddleengine` and `heddlecli` package docs, `PATTERN-heddle-instructions` and the Discussion stencil's marker note
name the core and the full glossary apart.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
