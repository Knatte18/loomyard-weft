---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed test compares the unexported canonicalRenameMechanic with the stencil's section. The assertion instead sits in TestJoinParts and requires the joined overview to end with the stencil's fenced section, so it pins the same text through the public surface and needs no new test function or export."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed sentences for LoomFragmentCardClaims, LoomFragmentRenameMechanic and LoomFragmentDesignWriteLimits claim more includers than the stencils have: the plan fixer writes cards and includes neither plan fragment. Each comment names a narrower group that holds."
  - id: F8
    disposition: fixed
---

## Changes

- F1: `loom-fragment-run-limits.md` says an own-entry step is never made and how the parent records its drop; each reader's own lines keep the timing.
- F2: `loom-plan-spec.md` gives both stencils' deployed paths and names the rename-mechanic section in the skeleton.
  The specs gate passed; no live hub copy of the new paths was read beyond the stencils directory listing, which holds `loom-block-plan-format.md`.
- F3: `loom-final-summary-spec.md` keeps the parse checks in the list and states the title cap, empty body and `Co-Authored-By` checks after it.
- F4: `description-rules` removed from the read-only allowlist in `internal/shellguard/readonly.go`, and from the sentence of the change description that named the entry.
- F5: `TestJoinParts` asserts the joined overview ends with the stencil's fenced section.
  Red-checked: with `unrelated` dropped from `canonicalRenameMechanic`, the run of `TestJoinParts` at tier 0 failed on that assertion; restored.
  `contracts/stencils` imports into the test without a cycle.
- F6: `specverb.HubOfCwd` replaces `beamcli.hubOfCwd` and `descriptionRulesHub`.
  `specverb` is no engine under `PATTERN-cwd-resolution`, so it may import `lymcwd`; the guard run passed.
- F7: the doc comments in `contracts/stencils/stencils.go` name groups.
- F8: `docs/overview.md` describes `description-rules` beside `output-paths`.
- Change description: the spec and verb bullet follows F3 and F4; `lym loom validate-description` is clean.
- Gate findings: the full diff-scope run failed two tests the branch had left stale.
  `TestTemplate_FillsWithAllMarkers` now passes the run-limits include to the review format.
  `TestDarnSpec` now anchors the sealed-expectation passage on the sentence that precedes it.
  The full run passed afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM (F7 comments state includes the code does not have): fixed, with narrower wording than the fork proposed for card claims.
- fix-code-consistency, LOW (F3 states the title cap twice): fixed.
- fix-code-consistency, LOW (`LoomFragmentRunLimits` comment still lists its includers): fixed.
- fix-proposal, LOW (F7 card-claims comment claims too much): fixed, merged with the consistency lens's MEDIUM.
- fix-proposal, LOW (F3 states the title cap twice): fixed, merged with the consistency lens's LOW.

## Disputed

## Deferred

## Rulings
