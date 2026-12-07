```yaml
lens: code-correctness
outcome: reported
```

Task: correctness review of the functions and branches this diff adds or changes, the code-correctness lens.

**Cases run**
- `alphabetCodes[glyph.TypeScript].declarationOwner` (`dottedOwner`):
  - Nil owner gives "", so the head is named at top level. Correct.
  - Owner `Shop.Cart` gives `Shop.Cart`. quarry's `nameTypeScript` shells `Shop` as a namespace and `Cart` as a class, then as a namespace. Correct.
  - An interface owner `Price` with the head `amount: number`: the ` {}` completion fails, `;` parses as a field and the id `Price.amount` is exact. Correct.
- `headRenameDeclaration` on TypeScript symbols:
  - Method `add(item: string): void` to `put` gives `put(item: string): void` under owner `Cart`. Correct.
  - Class `export class Cart` to `Basket`. Correct.
  - Later declarator `export const b` to `c`. Correct.
  - Accessor `get total(): number` to `sum` gives a property. Correct.
  - Field `private items: string[]` to `things` parses through `;` as a field. Correct.
  - A member named `items$` or `$reset`: wrong (finding 1).
  - A decorated method whose decorator holds its name: wrong (finding 2).
- `resignAccepted` (`resignNamesTarget`):
  - Head `add(item: string, count: number): void` on `Cart.add` gives the id `Cart.add`, which is accepted.
  - Head `put(...)` gives a different id, which is refused. Correct.
- `typeScriptResignWay`: a constant string for every input. Correct.
- `rejectedBodyWay` through `createHandleGlyph`:
  - The body `src/shop/cart.ts#Cart.remove(string)` fails the TypeScript parse with `member_parens`. The Go fallback rejects it because it is no self glyph, so `parseErr.Lang` is `TypeScript`, `namesRejectedBodies` is false, and the result is handle-name-failed with the TypeScript way forward. Correct.
  - The body `src/shop#draft` fails with `unit_extension`, which gives the same finding. Correct.
- `selfGlyphHolds` (`noUnitHold`): a directory self glyph `src/shop#` parses as a Go glyph and the member is a TypeScript glyph, so the languages differ and the result is false. Coverage falls through to `targetsCover` and `RefScope`. Correct.
- `nameFailureWay` (`noNameFailureWay`): returns "", so quarry's own error carries the way forward. Correct.
- `seedByPath` on a TypeScript hub:
  - `src/lib/math.ts#Calculator.add` and `plan:src/lib/math.ts#draft` both seed `src/lib/math.ts`.
  - `src/view.tsx#` seeds `src/view.tsx`.
  - `src/lib#` seeds nothing.
  - All correct.
  - `src/lib/#` fails to parse in both alphabets (empty segment, `checkGoUnit`), so it also seeds nothing, but as a malformed ref. That is outside this lens.

**Findings**

1. **MEDIUM · design** · `internal/planglyph/alphabet.go:88`, the TypeScript entry's `renameDeclaration: headRenameDeclaration`, via `internal/planglyph/handle.go:138`
   - Summary: a TypeScript member whose name starts or ends with `$` cannot be renamed. A plan gets a false blocking rename-old-unresolved that says the name "does not appear in its own signature".
   - Evidence:
     - `identifierMatcher` builds `\b&lt;name&gt;\b` (`internal/planglyph/handle.go:44`), and RE2's `\b` treats `$` as a non-word character.
     - For `items$(): Observable&lt;T&gt;`, the pattern `\bitems\$\b` finds no boundary between `$` and `(`. For `$reset()`, no boundary falls before a leading `$`.
     - quarry's TypeScript alphabet accepts `$` in identifiers (`glyph/typescript.go` `isTypeScriptIdentifier`), so such members resolve and can be cited.
   - Fix: give TypeScript an identifier matcher whose boundaries count `$`, or match the name only in the head after any decorators.

2. **MEDIUM · design** · `internal/planglyph/handle.go:138` (`headRenameDeclaration`) as the TypeScript entry uses it (`internal/planglyph/alphabet.go:88`)
   - Summary: a decorated method whose decorator contains its own name renames the decorator text, not the method. An example is `@HostListener('click') click(e: Event): void` renamed to `onClick`.
   - Result: quarry names the method under its old id, `Cart.click`, so canonicalization rewrites the draft handle to the old member's glyph. The rename-not-done-new check then finds a member that already exists.
   - Evidence:
     - quarry starts a method's span at its first decorator (`walkClassBody`, `start = decorator`) and cuts the signature from that point (`mint`: `w.src[declStart:bodyStart]`, with `declStart = d.start.StartByte()`). That is in quarry v0.6.0 `internal/engine/typescript.go`, at lines 546-550 and 697/712 of the read.
     - `renameSignature` swaps the first `\bclick\b` match (`internal/planglyph/handle.go:69-74`).
   - Fix: match the identifier only after the decorators end, or after the head's last decorator.

I made no tool calls. Every case was run from code already in context. I created no throwaway repositories.
