---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1 and F2 share `docs/overview.md`, so one commit (f2571da89) holds both.
  - `codexengine.go`: Codex's compaction limit is now nine tenths of the spec's context cap, so a capped Codex session stays below the cap.
    The `Prepare` doc line says the launch line carries a compaction limit below the cap.
  - `docs/overview.md`: the piecer paragraph says Codex compacts at a limit below the cap.
    The shuttle section gains a sentence on the launch cap: the claude engine's `autoCompactWindow` and its 100k floor, and the codex engine's `model_auto_compact_token_limit`.
- F3 (commit 16ccf7c91): `TestPrepare_ContextCapReachesSettings` is folded into the advisor settings test, renamed `TestPrepare_AdvisorAndContextCapReachSettings`.
  Its table gains `cap` and `wantErr` columns and the rows `CapAtTheFloor` and `CapBelowTheFloor`; its doc comment and `//testtiming:keep` reason cover both keys.
  - Red-check: with the floor check in `claudeengine.go` and the `autoCompactWindow` write in `settings.go` broken, `CapAtTheFloor` failed (`autoCompactWindow = <nil>; want 100000`) and `CapBelowTheFloor` failed (no refusal, 8 artifacts left).
    Both breaks were restored, and `git diff` then showed only the intended files.
  - The `advisorModel` assertions keep their logic and were not red-checked: no break of the advisor key belongs to this change.
- Self-check follow-up (commit f6d09ae51): the numerator and denominator of the Codex share are named constants.

Gate: `lym gate test` over `codexengine` and `claudeengine` passed; `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the bare divisor `10` beside a constant documented in tenths. Fixed as proposed, with named numerator and denominator constants.
- fix-proposal, LOW: the divisor `10` as a bare literal. Merged with the fix-consistency finding above and fixed the same way.
- fix-proposal, LOW: no test of the Codex `Prepare` scaling. Not fixed: the fix-check rubric names a missing single-value test as no finding unless its break lands wrong code or corrupts state, and a wrong share here does neither.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
