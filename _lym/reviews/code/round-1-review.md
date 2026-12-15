---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: contracts/specs/loom-plan-spec.md:322
    summary: "From the second renumber on, the stated rule for frozen references is false: they keep the numbering they were written with, not the one before the call, and frozen_mentions omits a stale card id."
    fix: "Change wording only, no code. State two facts in every text that describes frozen references: (1) a reference in frozen text keeps the numbering it was written with, which can be older than the numbering before this call when an earlier call already renumbered; (2) `frozen_mentions` lists the lines whose references this call would otherwise have rewritten or reported, so a line an earlier call left stale can be missing. Sites: contracts/specs/loom-plan-spec.md:322-323 (the sentences starting `A reference there reads by` and `The verbs list each line`; keep that a card id's slug, not its number, names the card, and that no one edits the lines); internal/loomcli/renumber.go:290-293 and 330-333 (the same paragraph in both --help texts; keep `leave those lines as they are`); internal/loomcli/doc.go:185-186; internal/planparser/renumber.go:89 (the FrozenMentions sentence of the RenumberResult doc)."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/planparser/renumber.go:68
    summary: The ProseMention doc comment describes only a bare reference with no faithful rewrite, but FrozenMentions now uses the type for frozen lines that hold card ids and rewritable bare references too.
    fix: "Reword the ProseMention type comment at internal/planparser/renumber.go:68-69 to what every use shares: one plan line a renumber left holding a card reference it did not rewrite, with Text the line as the renumber leaves it. Drop the two example causes there, since the ProseMentions and FrozenMentions sentences of the RenumberResult comment already say why a line is listed."
---

The change does what the board entry asks, through its first option.
Both verbs leave done cards and the overview outside its Card Index byte-identical, and still renumber pending cards and the Card Index.

Answers to the round's focus:

- **Both verbs, protected text.**
  `runCardVerb` passes `runplan.FrozenPlanFiles` to insert and remove alike.
  A frozen card is neither journaled nor written.
  The overview is restored on every line outside the span `cardIndexBounds` gives, the same span `OverviewWithoutCardIndex` cuts for the frame hash.
  Cards of an in-flight or failed batch are still rewritten, and the validator does not protect them.
- **Agreement with the validator.**
  `FrozenPlanFiles` reads "done" as `EditedDoneCards` does: terminal with status done.
  It freezes the overview on the condition `overviewFrameEditedFindings` uses, a state with at least one batch record.
  Where they differ, the verbs freeze more: a done card without recorded hashes.
- **Tests.**
  `TestRenumberVerbs_KeepFrozenPlanText` runs each verb and then `validate-plan` against a recorded frame and card hash, so the old rewriting would raise both findings.
  The frozen rows in `internal/planparser/renumber_test.go` check the text on disk.
  I did not run the tests against the code without the fix.
  Tier 0 of `internal/planparser`, `internal/runplan` and `internal/loomcli` passes on the branch: 2946 passed, 0 failed, 45 skipped.
- **Docs and wording.**
  They match the code for a first call; F1 covers later calls.
- **Scope.**
  The two verbs are the only production callers of `InsertCard` and `RemoveCard`.

### [LOW] The rule for frozen references is false after a second renumber

**Location:** contracts/specs/loom-plan-spec.md:322

**Issue:** The spec says a frozen reference "reads by the numbering before the call" and that the verbs list "each line holding such a reference".
Both hold for the first call only.
Take a plan with alpha done, then beta, gamma and delta, whose frozen framing holds `4-delta`.
An insert at 3 makes delta card 5 and leaves the text.
A second insert at 3 builds its slugs from the current plan (`internal/planparser/renumber.go:282-284`), where card 4 is gamma.
`cardIDTokens` then skips `4-delta` on the slug mismatch (`:499-502`), so a line holding only that id is stale and unlisted.
A frozen `card 4` still means delta by the original numbering, not card 4 as numbered before the second call.
The plan files stay right and the validator still accepts them, so only the stated rule and the report are wrong.
I traced this by reading and did not run it.
Both `code-correctness` and `code-affected-set` reported it, the latter as MEDIUM; LOW fits because no plan text or verdict goes wrong.

### [NIT] The ProseMention comment no longer covers its uses

**Location:** internal/planparser/renumber.go:68

**Issue:** The comment limits the type to a line with "a bare card reference a renumber has no faithful rewrite for".
`keepFrozenLines` also builds `ProseMention` values for frozen lines whose card ids or bare references could have been rewritten.

## Rejected

- Implementer prompts read `## Shared Decisions` with no note that its card numbers may be stale (`code-affected-set`, LOW): leaving protected references untouched is an option the board entry names, and restoring them by hand left the same text before this change. The entry asks for no stencil change.
- "A begun card is frozen" in the position refusal and in the `LastBegunCard` comment conflicts with the new meaning of frozen (`code-affected-set`, NIT): the diff changes neither text, and both explain why a begun card cannot be moved or removed.
- `validate-plan` still refuses any overview change on a run with no recorded frame and no baseline copy (handler): that check protects the whole overview, and `loom-rubric-plan-review.md` already says a card-set change there needs a fresh run.
- The new loomcli test only asserts that the two check names are absent, so a `validate-plan` that failed early would pass it (handler): the same test first requires a clean `validate-plan`, a heading-only card is reported as a `card-missing-field` finding rather than a parse error, and the planparser rows check the files on disk.
