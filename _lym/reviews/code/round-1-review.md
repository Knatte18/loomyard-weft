---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/darnengine/spec.go#followupNoteSlug
    summary: The cut maps distinct task slugs to one note slug, so one research task's writer rewrites another entry's follow-up note, or names the task's own slug.
    fix: "In internal/darnengine/spec.go, make followupNoteSlug give a cut slug a hash tail, as internal/adoptcli/fixloop.go#fixSlugPrefix does. When len(slug)+len(followupNoteSuffix) > boardengine.MaxSlugLength, return strings.TrimRight(slug[:room], \"-\") + \"-\" + the first N hex digits of sha256.Sum256([]byte(slug)) + followupNoteSuffix. Declare N as a named constant (6, matching fixSlugHashDigits). Set room to boardengine.MaxSlugLength - len(followupNoteSuffix) - 1 - N. Leave a slug that fits uncut and tail-free, so `fix-the-thing-decisions` stays. Update the followupNoteSlug doc comment and the doc.go line 34 sentence to say a cut slug carries a hash of the full task slug. In internal/darnengine/spec_test.go, change the longSlug row's expected value to the literal the new rule gives: `measure-gate-time-` followed by the first six hex digits of the SHA-256 of `measure-gate-time-per-package-ab` (compute them once with sha256sum and write them as a literal), then `-decisions`. Room is 15, so `measure-gate-ti` is the cut, no hyphen to trim. Recheck the literal by hand before writing it. Pin the clash this finding names by adding one row in the same table for in.Slug = `measure-gate-time-per-package-cd`. Its wantAfterStep4 carries its own note-slug literal, computed the same way, and its wantNotInPrompt carries the first row's note slug. Unverified: that the row, with the old code, fails; run the row once against the pre-fix function to see it fail. Also update _lym/landing/summary.md: drop the Open risks bullet about the prefix clash and the Design decisions wording that no hash tail is added."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/darnengine/spec.go#followupNoteSlug
    summary: The cut counts bytes, so a non-ASCII task slug can be split inside a rune and the prescribed note slug becomes invalid UTF-8.
    fix: "In internal/darnengine/spec.go#followupNoteSlug, after computing room and before slicing, step room back while room > 0 and !utf8.RuneStart(slug[room]) (import unicode/utf8), so the cut lands on a rune boundary. No new test row is needed. The board puts no character rule on slugs beyond length and file-name checks (internal/boardengine/task.go:511-536), so such a slug can reach the function."
---

### [MEDIUM] A cut note slug can clash with another entry's slug

**Location:** `internal/darnengine/spec.go#followupNoteSlug`

**Issue:** Any two task slugs that share their first 22 bytes, once a trailing hyphen is trimmed, get the same note slug.
`measure-gate-time-per-package-ab` and `measure-gate-time-per-package-cd` both give `measure-gate-time-per-decisions`.
Sibling research tasks named for one study with a trailing qualifier are a likely case.
The passage says "a later spawn rewrites the same note".
On an existing slug, the board's add refusal says "pick another slug, or edit the existing entry" (`internal/boardengine/expect.go:71`).
So the second task's writer edits the first task's note and overwrites the findings it lists, which loses record content.
A task slug of 31 or 32 bytes ending in `-decisions` gets its own slug as its note slug, for example `measure-gate-time-per-decisions`.
The writer is then pointed at its own task's entry.
The repository's other cut for a board slug, `internal/adoptcli/fixloop.go#fixSlugPrefix`, adds a SHA-256 tail of the full subject for exactly this case.
The change description records the clash as an accepted open risk, but that is the writer's own claim, and no ruling settles it.
This merges two cases the code-correctness lens raised as separate findings (MEDIUM and LOW), because the same hash tail fixes both.

### [LOW] The byte cut can split a multibyte rune

**Location:** `internal/darnengine/spec.go#followupNoteSlug`

**Issue:** `slug[:room]` cuts at byte 22.
The board accepts any slug that passes its length and file-name checks, so a non-ASCII slug can reach this function, and the cut can land inside a rune.
The prescribed slug is then invalid UTF-8, and a JSON round trip replaces the broken bytes with U+FFFD, which changes both the slug and its length.
`internal/beamcli/mergeparent.go` cuts the same way, so this is a rare case, and one the repository already tolerates.

## Rejected

- Import edge `internal/darnengine` → `internal/boardengine`: allowed. darnengine is not a leaf package under PATTERN-leaf-packages, boardengine imports no recipe package, and two sibling packages already cut against `boardengine.MaxSlugLength`.

## Focus answers

- Clash and "a later spawn rewrites the same note": yes, a clash is possible. Raised as F1.
- Every board slug rule: the result is at most 32 bytes, never `root`, and holds no separator, colon or `..`, because none of those can be created by a cut or by adding `-decisions`. The only gap is the rune split in F2. The empty slug cannot reach the function.
- Other places that state the slug: none. The stencil has no engine blocks, the `-decisions` grep finds only the new constant and the doc line, and `docs/overview.md` never names the slug.
- darnengine importing boardengine: allowed, see Rejected.
- TestDarnSpec: the new row fails if the cut, the hyphen trim or the fill breaks. An off-by-one that cuts one byte short is invisible on this input, because byte 22 is the trimmed hyphen. A missing case is not a finding under the test-economy rule.
