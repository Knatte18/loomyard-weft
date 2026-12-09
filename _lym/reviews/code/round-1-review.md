---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/lenses/config_test.go:443
    summary: The diff adds four assertions on the static prose of the fix-code-consistency lens text, which the rubric's test economy rule names as a finding; review, not a test, guards that wording.
    fix: "In internal/lenses/config_test.go, delete the \"fix-code-consistency\" entry (its key and its four phrases, lines 443-448) from the lensName-to-wantSentences map in TestConfigTemplate_DecodesAndIsSelfConsistent, and drop the matching sentence in _lym/landing/summary.md (\"The new lens's set re-run sentences are pinned, so a later edit cannot drop one to shorten the text.\"). Leave the lens-count, fan-size and fan-order rows as they are. Unverified: whether the operator wants these pins kept as a guard for the quality point; if so, the parent may rule them in scope instead."
---

### [LOW] New assertions pin the static prose of the fix-code-consistency lens

**Location:** `internal/lenses/config_test.go:443-448`

**Issue:** The diff adds a `fix-code-consistency` row to the phrase-pin map in `TestConfigTemplate_DecodesAndIsSelfConsistent`, asserting four phrases of the lens text.
The rubric's test economy bullet names "a new assertion on the static prose of a stencil, spec, doc or other text" as a finding, and `pattern/PATTERN-test-speed.md:336-340` says review guards the wording.
The change description justifies the pins by the operator's quality point (`_lym/landing/summary.md:19`), but that point asks the text to keep every check, which this review confirmed, not for a test.
No goal point of the board entry asks for the pins (raised by the code-scope lens as a LOW `scope` finding on the same hunk, merged here).
Severity stays LOW: the lens text is a config template value rather than a stencil, and the same test already pins phrases of other lenses, so this follows the file's own convention and costs nothing at tier 0.

## Holistic review

- The new lens text keeps every check of `fix-affected-set` (`internal/lenses/template.yaml:364-370`):
  the set premise (with "docs" added to the set kinds, as the study's text has it),
  the per-finding search rerun with one tool call per finding,
  coverage of every member and not only those the review named,
  the over-cap fallback to the most severe findings first, worded as `fix-affected-set` words it,
  and the unchecked list, reworded to "each finding whose set you left unchecked", which names the same thing.
  The study's proposed text folded the cap clause away; the diff keeps it, which the operator's quality section requires.
- The twin check of `fix-consistency` is kept word for word.
  Its sibling list changes from "decision, card, criterion, row" of "the changed text" to "caller, test, doc" of "the changed code";
  that is the study's own text, which the board entry adopts, and it fits a Code-Review fixer.
- `fix-code` lists exactly the three lenses; `fix-plan` and `fix-discussion` and both old lenses are unchanged.
  No other fan, overlay under `internal/lenses/sets/`, hub base file or doc names the old `fix-code` members.
- The study's preamble and its README index entry both say `acted-on`, the index outcome opens without a status word as `PATTERN-research-preamble` asks, and the rest of the report is untouched.
  The entry carries no commit hash, which no rule requires and which the change cannot know before it lands.
- The commit message's "one fork in four" matches the fan going from four lenses to three.
- Merge danger `two-way` with blast radius `lenses` holds: the diff changes a template default only, no record format or setting meaning.

## Rejected

- code-tests lens's MEDIUM severity for F1: kept at LOW, since the PATTERN rule names stencils and this test already pins other lens texts by the same convention.
- code-scope lens's separate LOW `scope` finding on the phrase pins: same hunk and same defect as F1, merged into it.
