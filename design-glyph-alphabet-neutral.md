# No named glyph alphabet outside the alphabet registry and the plan kinds, and a TypeScript lens set

`glyph-alphabet-neutral` · Task · enhancement, parsers, webster, quarry, lenses, pattern · running · Code-Burler-Review

Decision record: [Sketch](decision-glyph-alphabet-neutral.md)

Filed from the Sketch `typescript-support`.

Takes: The record as it stands.
Delivers: D5 whole: the glyph-malformed hint names every other row whose alphabet parses the entry, read from the table; checkRenameNamespacePair runs for a plan kind whose entry says a slash-free self glyph names no path; the batcher's re-sign filter reads resignsMembers alone; ParseMintedCSharpID moves into the csharp plan kind's code, with targetdirs.go's fallback behind the plan kind and resign.go reaching it through the csharp kind; the tier0 alphabet scan in internal/planglyph over non-test Go files under internal/ and cmd/, with its exempt files listed by path. The PATTERN-language-table rule text in PATTERN.md and the alphabet scan in its background. D16 whole: internal/lenses/sets/typescript.yaml over the neutral base.
Exports: the plan kind entry's minted-id parse and slash-free-self-glyph flag, called by planparser validate.go and targetdirs.go, batcher boundary.go and planglyph resign.go in this part; the lens set typescript, picked by lenses' embedded set loader through a hub's lenses.lens_set.

The part changes these packages:

- internal/planparser (about 130 changed lines)
- internal/batcher (about 15 changed lines)
- internal/planglyph (about 120 changed lines)
- internal/lenses (about 45 changed lines)
- pattern (about 10 changed lines)
