---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/glyphchain_python_test.go:182
    summary: The canonical-handle check cannot fail on four rows whose draft handle already is the expected canonical text, and its bare substring match admits a wrong rewrite such as a suffixed name.
    fix: "In the gates table of TestGlyphChain_Python, give each of these rows a draft that differs from its canonical: the not-yet-built Create row (line 92) takes draft `plan:shapes.circle#draft` like the built Create row at line 86, which already shows the Python plan gate rewriting `#draft` to `#perimeter`; the two module-function rename rows (lines 119 and 126) and the class rename row (line 144) take a to-side draft in another unit, such as `plan:shapes.geo.square#surface` and `plan:shapes.geo.square#Ring`, keeping canonical `plan:shapes.circle#surface` and `plan:shapes.circle#Ring`, the way newRenameLeg drafts the Go rows in a wrong unit (glyphchain_helper_test.go:107). Unverified: that the Python plan gate moves a wrong-unit rename draft into the old glyph's unit; if it does not, the row's findings change and that is a further known gap to pin with a gap note, not a reason to keep a draft equal to its canonical. Then anchor the check at line 182 with backticks, strings.Contains(got, \"`\"+tt.canonical+\"`\"), as the drift check at line 255 already does. Unverified: that each changed row's check still fails once canonicalization is broken."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/planglyph/glyphchain_python_test.go:279
    summary: "The record asks for faults [a]-[f] pinned as known gaps and groups [e]+[f] under RefScope reading module self glyphs as paths; the scope-guard table pins only the dotted module, and no row pins a one-segment module or package self glyph, which RefScope reads as a directory named after the unit."
    fix: "Add a row to the scope guard table of TestGlyphChain_Python after the dotted module row at line 279: name \"its package self glyph does not cover it\", targets []string{\"shapes#\"}, want []string{circleFile}, gap \"a one-segment module or package's scope is read as a directory named after the unit, not the directory the package is under its source root\". RefScope (internal/planparser/targetdirs.go:176) gives directory `shapes` for `shapes#`, which differs from `src/shapes`, the directory of circleFile, so ScopeGuard reports the created method today. Unverified: that [f] is this case; the record does not define [f], and the reading rests on board note B5's Cause, which names the one-segment module beside the dotted one."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:20
    summary: The change description says the test pins five Python defects and then lists four root causes, while the decision record names six faults [a]-[f]; the count matches neither the list nor the test's five gap rows as a count of defects.
    fix: "In _lym/landing/summary.md, replace \"The test pins five Python defects as known gaps\" with \"The test pins the known Python defects as gaps\", so the sentence names no count and the four bullets that follow stand as the root causes."
---

The diff adds `TestGlyphChain_Python` over a new fixture under `internal/planglyph/testdata/pythonchain` and moves the edit loop out of `commitEdits` into `applyEdits`.
It traces to the board entry and the added parent decision: the test runs resolve, both plan gates, done-checks, drift and the scope guard over module, member and file glyphs, Create handles and renames.
It adds no trial cases and fixes no production code.
The four follow-up notes B2 to B5 exist on the board.
`lym gate test ./internal/planglyph` passed at tier0.

### [MEDIUM] Canonical-handle check passes without canonicalization

**Location:** `internal/planglyph/glyphchain_python_test.go:182`

**Issue:** These rows have a card draft identical to `tt.canonical`, so the `strings.Contains` check holds whether or not the plan gate rewrote card 1:
the not-yet-built Create row (`plan:shapes.circle#perimeter`), both module-function rename rows (`plan:shapes.circle#surface`) and the class rename row (`plan:shapes.circle#Ring`).
A name such as "renames to the canonical handle" is then never checked.
The unanchored substring also accepts a rewrite to `#perimeterX`.
The Go legs avoid this by drafting in a wrong unit.

### [MEDIUM] Gap [f] has no pinned row

**Location:** `internal/planglyph/glyphchain_python_test.go:279`

**Issue:** The added decision asks for each of [a] to [f] pinned as a known gap.
Rows pin [a] (method Create), [b] (method rename), [c] (method re-sign), [d] (rejected handle body) and [e] (dotted module scope).
None pins the one-segment module or package self glyph that note B5 names beside the dotted case, so a fix of that case changes no row.

### [LOW] Change description miscounts the pinned defects

**Location:** `_lym/landing/summary.md:20`

**Issue:** "five Python defects" is followed by four bullets, and the record names six faults grouped into four root causes.

## Rejected

- code-tests lens NIT on the unanchored substring match: folded into F1, which carries the same fix.
- code-tests lens LOW on the vacuous rename checks: same defect as F1, kept once at MEDIUM since the rows' names state a canonicalization the check cannot catch failing.
