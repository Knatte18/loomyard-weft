---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/handle.go#identifierMatcher
    summary: A TypeScript member whose name starts or ends with $ (such as items$ or $reset) never renames, because the \b boundaries of identifierMatcher treat $ as a non-word rune, so headRenameDeclaration reports a false blocking rename-old-unresolved.
    fix: "In internal/planglyph/handle.go, stop matching the declared identifier with the regular expression \\b<name>\\b. In renameSignature, find the identifier with a strings.Index loop from searchFrom instead, and accept the first occurrence whose rune before and rune after are both absent or not identifier runes. An identifier rune is a letter, a digit, _ or $, by unicode.IsLetter and unicode.IsDigit. Go and Python identifiers hold no $, so their matches do not change, and a name that opens with a non-ASCII letter now matches too. Delete identifierMatcher and identifierPattern once nothing calls them. Grep the package for other callers before deleting; none was found in the reading for this review. Add a row to TestGlyphChain_TypeScript in internal/planglyph/glyphchain_typescript_test.go that renames a method named with a trailing $, which needs one such method in testdata/typescriptchain/src/shop/cart.ts."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/handle.go#headRenameDeclaration
    summary: "For a decorated TypeScript method, quarry's signature opens at the first decorator, so a decorator that holds the method's name gets the swap instead. For example, @HostListener('click') click(e: Event): void renamed to onClick changes the decorator text. quarry.Name then names the old member, and canonicalization rewrites the Rename handle to the old glyph."
    fix: "Make a Rename's new head swap the identifier after any leading decorators, never inside them. In internal/planglyph/handle.go, add a TypeScript rename-declaration function to the alphabet registry's code, such as typeScriptRenameDeclaration. It is headRenameDeclaration with a searchFrom past the head's leading decorators. That offset comes from a scan over sym.Signature: while the text at the offset, with leading whitespace skipped, opens with @, skip the decorator's dotted name and an optional parenthesized argument list. Balance the parentheses, and skip ' \" and ` strings inside them. renameSignature's search then starts from that offset. Point the glyph.TypeScript entry's renameDeclaration in internal/planglyph/alphabet.go at it, and leave the Python entry on headRenameDeclaration. Python's def head does not open at a decorator: quarry's python.go reads decorators separately. Add a decorated method whose decorator argument holds its own name to testdata/typescriptchain/src/shop/cart.ts. Then add a TestGlyphChain_TypeScript row that renames it and asserts the canonical handle carries the new name."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:40
    summary: The change description's design decision names `src/shop/#` as a directory self glyph that parses in the Go unit alphabet, but quarry's checkGoUnit rejects that spelling's empty last segment, so it is malformed in both alphabets. Commit b4d05a273 fixed the same spelling in the test.
    fix: "In _lym/landing/summary.md, in the Design decisions bullet that begins 'A directory spelled as a self glyph', change `src/shop/#` to `src/shop#`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/planparser/seed_test.go:154
    summary: The new TypeScript seed row spells its directory case `src/lib/#`, which neither alphabet parses (empty last segment), so the row passes for a malformed ref and pins nothing about a directory self glyph.
    fix: "In internal/planparser/seed_test.go, in the row ATypeScriptPlanSeedsTheFileOfAPathOrAGlyphOnATypeScriptHub, change the card ref `src/lib/#` to `src/lib#`, and change the matching want entry to {Ref: \"src/lib#\"}. It is unverified whether that row fails if seedByPath seeds a directory self glyph as a file. Check it once by temporarily breaking seedByPath."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/doc.go:139
    summary: The package doc still says a none-kind plan on a hub whose kind is none seeds its cards by path. With the typescript alphabet set, seedByPath also seeds from a glyph or plan handle whose unit is a source file of the hub's row.
    fix: "In internal/planparser/doc.go:139, change 'or by path on a hub whose kind is none too' to 'or, on a hub whose kind is none too, by path or by a glyph or plan: handle whose unit is a source file of the hub's row'."
---

### [MEDIUM] TypeScript members named with `$` cannot be renamed

**Location:** internal/planglyph/handle.go#identifierMatcher

**Issue:** `identifierMatcher` builds `\b<name>\b` (handle.go:44), and `renameSignature` uses it to find the declared identifier in the old head.
RE2's `\b` counts `$` as a non-word rune.
For `items$(): Observable<T>`, no boundary falls between `$` and `(`, and for `$reset()`, none falls before the leading `$` after a space.
quarry's TypeScript alphabet accepts `$` in identifiers (`isTypeScriptIdentifier` in quarry v0.6.0 `glyph/typescript.go`), so such members resolve and can be cited.
A Rename of one ends at `renameSignatureUnrenamed`, which blocks the plan with a detail that says the name is missing from its own signature.
The `value$` naming of observables is common TypeScript usage, and this change is the first to send `$` names to this function.

### [MEDIUM] A decorated TypeScript method's rename swaps the name inside its decorator

**Location:** internal/planglyph/handle.go#headRenameDeclaration

**Issue:** quarry v0.6.0 starts a class method's span at its first decorator (`walkClassBody` sets `start = decorator`).
`mint` cuts the signature from that point (`w.src[declStart:bodyStart]`), so the signature carries the decorators.
`headRenameDeclaration` hands that signature to `renameSignature`, which swaps the first whole-word match of the old name.
For `@HostListener('click') click(e: Event): void`, that match is inside the decorator's string argument.
The derived head still declares `click`, `quarry.Name` answers `Cart.click`, and `CanonicalizeHandles` rewrites the pair's new handle to the old member's glyph without a finding.
Python is unaffected, since quarry's Python def head does not open at its decorators.

### [LOW] The change description spells a directory self glyph that does not parse

**Location:** _lym/landing/summary.md:40

**Issue:** The description says `src/shop/#` fails the TypeScript extension rule and so parses in the Go unit alphabet.
quarry's `checkGoUnit` rejects the empty segment after the trailing slash, so the ref is malformed in both alphabets.
The last commit of the range, b4d05a273, made the same correction in the scope-guard test.

### [LOW] The seed test's directory row uses a malformed ref

**Location:** internal/planparser/seed_test.go:154

**Issue:** `src/lib/#` fails both alphabets, so `refUnit` returns the raw body and `path.Ext` finds no extension.
The row passes, but it does not show that a directory self glyph seeds no file, which is what it reads as.

### [LOW] The planparser package doc still says a none-kind hub seeds by path only

**Location:** internal/planparser/doc.go:139

**Issue:** The diff edits line 138 but leaves line 139 saying a hub whose kind is none seeds by path.
`seedByPath`'s own doc and the two docs this diff changes say a glyph or `plan:` handle seeds its file too.

## Rejected

- Handler check of `redundant-package-target` for TypeScript: a directory self glyph such as `src/shop#` beside `src/shop/cart.ts#Cart.add` is not flagged, because the member is keyed by its file path. This leaves one lint silent and produces no wrong result. Python plans get no such finding either, so it is no defect of this change.
- Handler check of quarry v0.5.0 to v0.6.0 for Go, C# and Python effects:
  - The resolve gate now drops a Python parse only when TypeScript alone also accepts the target.
  - The lossy flag changes only for TypeScript.
  - The Expand head-span check moved inside the type arm without changing the all-type case.
  - The `.ts` comment-header entry left the extension map because TypeScript now has its own strategy.
  - None of these touches a lym path for those alphabets or a record lym stores, so the pin commit's claim holds.
- Handler check of the Merge danger call: two-way with blast radius plans fits, since the diff changes no stored record format and only turns on glyph checks for TypeScript plans.
