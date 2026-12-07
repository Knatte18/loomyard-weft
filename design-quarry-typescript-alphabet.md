# Plans cite TypeScript through quarry v0.6.0

`quarry-typescript-alphabet` · Task · feature, quarry, parsers, gate, docs

Decision record: [Sketch](decision-quarry-typescript-alphabet.md)

Depends on: [`typescript-red-first-docs`](design-typescript-red-first-docs.md), [`counter-kind-registry`](design-counter-kind-registry.md), [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md), [`import-closure-node-dist`](design-import-closure-node-dist.md), [`typescript-scope-row`](design-typescript-scope-row.md), [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)

Filed from the Sketch `typescript-support`.

Takes: quarry's v0.6.0 tag (second Open risk); the typescript row from typescript-scope-row and D4's seeding by path. The part reads quarry's changes from v0.5.0 to v0.6.0 when it bumps the pin and adapts to any it finds.
Delivers: D15 whole: go.mod and go.sum's quarry pin from v0.5.0 to v0.6.0, alphabetCodes' entry for quarry's typescript alphabet whose units are file paths and whose self glyph is the file, with no minted ids and no re-sign, the typescript row's plan.glyph_alphabet (the last D2 value), and docs/languages.md's row naming the alphabet.
Exports: alphabetCodes' typescript entry, read by planglyph's codeOf through the row's plan.glyph_alphabet in this part.

The part changes these packages:

- internal/planglyph (about 90 changed lines)
- internal/planparser (about 40 changed lines)
- internal/langtable (about 5 changed lines)
- docs (about 5 changed lines)
