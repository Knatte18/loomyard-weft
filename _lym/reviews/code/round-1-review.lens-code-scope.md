```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries)
- G0 (Decision): the full glossary stays whole and is read on demand.
- G1: split the glossary into a short core that the orch prompt carries and a full glossary read on demand.
- G2: the core holds the everyday terms (board, entry, task, note, project, run, recipe, decision record, Sketch, autonomy), one defining clause each with its banned words.
- G3: the full glossary stays one file with every term, reached on demand, and the core says where it is and when to read it.
- G4: the rule to name a ruled-out word, and the rule to add a new term, stay in the core.

**Changes and what they trace to**
- C1. New `internal/heddleengine/glossary-core.md`, plus the `shipped.go` change that embeds `glossaryCoreText` and points the `lym-glossary` entry at it (`shipped.go:40-44`, `:63`). Traces to G1, G2 and G4. Lines 3-8 of the core keep the name-the-term rule and the add-a-term rule.
- C2. `glossary.md:4-5`, a line pointing at the core. Traces to G0 and G1: it records the split in the full glossary, which otherwise stays unchanged.
- C3. The new verb `lym heddle glossary` (`verbs.go:87-109`), its registration and the pre-run exception (`cli.go:69`, `:77`), and the group's `Short` and `Long` text. Traces to G3, which asks for the full glossary on demand. The core names the verb at `glossary-core.md:6-7`.
- C4. Docs:
  - the `Glossary()` and `GlossarySlug` doc comments in `shipped.go`;
  - the `heddleengine` `doc.go` lines 5-7;
  - the `heddlecli` `doc.go` and the file header of `verbs.go`;
  - `PATTERN-heddle-instructions.md:13-14`;
  - the marker comment in the discussion stencil.

  All are forced by C1 and C3, which made the old text stale.
- C5. Tests:
  - the `render_test.go` expectations move to the core, forced by C1;
  - the glossary assertion in `cli_integration_test.go:578-580` is forced by C3;
  - `TestCoreGlossaryTermsAreInTheFullGlossary` (`shipped_test.go:149-178`) traces to G3: the full glossary keeps every term, including every core term.

**Which changes build each decision**
- G0: C2 and C3.
- G1: C1 and C2.
- G2: C1. Every named term is present. The extra terms (row, gate, card, change description, landing, knock-off) fall under the entry's "such as".
- G3: C3, the core's lines 6-7 from C1, and C5's consistency test.
- G4: C1, lines 3-8 of the core.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built by at least one change. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

I made no tool calls and created no throwaway repository.
