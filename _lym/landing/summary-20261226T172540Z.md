# Read every language of a hub outside the test gate too

A hub's languages are the row of `gate.scoper` and each row a tier names.
Several places read `gate.scoper` alone, so a hub of Go and Python got the behavior of only one of them.
These now read every language of the hub, in any combination and whichever of them `gate.scoper` names:

- **Shell guard:** a run may start the interpreters of each hub language.
  `shuttle.deny_python` still refuses Python.
- **Session settings:** the settings a language exports are merged over the hub's languages.
- **Build caches and machine setup:** the routine trim covers each language's cache, a cache several share once,
  and `lym machine setup` checks each language's programs.
  The `buildcache` segment of `lym cleanup` now reports a list, `caches`.
- **Review lenses:** `lenses.lens_set` may be a list, such as `[go, python]`.
  In a list each layer's lenses cover only files of its language, and the base lenses cover the rest.
  A single name reads as before.
- **Plans:** a plan may change code of several languages under any one `language:`, with no need for `language: none`.
  Each member glyph and `Create` handle is read in its own language.
  Go-only checks run in every plan that names Go code, and leave the refs of the other languages alone.

## Design decisions

- A ref is read in another language than the plan's only when a card names a source file of that language.
  A plan of one language therefore keeps its refusals, and a ref that only another alphabet parses is still malformed there.
  The finding's way forward says to name the file, under `Uses` when the card does not change it.
- A member whose unit is a source file is read in that file's language alone.
  Any other is read in the languages of the files on its own card, then the plan's own, then those of the other cards.
  A `Create` handle several languages can read takes the first one that can name its declaration head.
- `plan-language-mismatch` no longer suggests `language: none`, which turned the glyph checks off.
- No code that chooses between the languages names one.
  Broad tests go over every row of the shipped language table, so a new row is covered with no edit.
- The Go extras of `internal/gatecli` still read one language and are left out here.

No top-level test function is added.
`TestGlyphAlphabets_StayInTheAlphabetRegistry` is a renamed test: plan kinds no longer name a glyph alphabet, so their exemption is gone.

Not tried by hand: a whole run in a real hub of two languages.

## Merge danger

**Door:** two-way
**Blast radius:** plans
