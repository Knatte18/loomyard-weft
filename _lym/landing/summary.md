# Orch prompt carries a short core glossary; the full one is on demand

The shipped `lym-glossary` heddle entry put all of `internal/heddleengine/glossary.md` into every orch prompt.
Many of its lines run to several clauses, and many terms come up only now and then.
The orch prompt now carries a short core, and the full glossary is printed on demand.

## What changes

- New `internal/heddleengine/glossary-core.md` holds the terms in everyday use, one defining clause each, with their banned words.
  The `lym-glossary` entry is now embedded from it, so every orch prompt carries the core instead of the full text.
- The core keeps the rule that a word a line rules out is named, and that a settled term the glossary lacks is added to it.
  It also says where the full glossary is and when to read it: before naming a term the core lacks, and when someone uses one.
- `glossary.md` stays the one file with every term.
  A short note at its top says a change to a term with a core line changes that line too.
  `Glossary()` still returns it, and is no longer an entry.
- New verb `lym heddle glossary` prints the full glossary.
  It needs no hub and writes nothing, so `resolvePersistentPreRun` skips hub resolution for it, and for it alone.
- The Discussion template's comment, the package docs and `pattern/PATTERN-heddle-instructions.md` name the split.

## Design decisions

- The core is a second hand-kept file rather than a generated extract.
  Which terms are everyday is a judgment, and a core line is a rewritten clause, not a cut of the full line.
  The two-way notes in both files are what keeps them in step.
- The hub-resolution skip tests the verb's name and that its parent is the `heddle` group,
  so another command named `glossary` elsewhere is not affected.
- `render_test.go` now expects the core text in the orch passages.
  No test asserts on the glossary's prose.

## To check by hand

- Read `glossary-core.md` against `glossary.md`: each core line should agree with its full line,
  and no term the orch uses with the operator in most turns should be missing.
- Run `lym heddle glossary` outside any hub and confirm it prints the full glossary.
  `TestHeddleCLI` covers this, but it was not run as a built binary.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
