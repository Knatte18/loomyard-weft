---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A refusal in codexengine's Prepare was not made: internal/shuttleparity's PrepareEach runs every producer through every engine's Prepare and fails on an error (prepare.go: \"Prepare refuses no requirement\"), so TestProducers_CodexManifestHoldsClaudes would fail on the answerer. A new `read-only` engine requirement, which a ReadOnly spec states at Start and Claude alone meets, refuses the launch instead."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The orch verdict covers both halts and full (stopclass ActionResume and ActionDesignQuestion), so the proposed per-verdict chase rule would leave a stall at halts unposted, and an unconditional narrower-reading rule would widen to halts. The module picks a closing rule stencil by level instead, for the chase and the question."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The HandOn branch moved below the state checks as proposed. The proposed Forwards lookup in handOnQuestion misses a forward already answered and removed, so addForward now drops the answerer entry in the same record write instead."
  - id: F9
    disposition: fixed-differently
    reason: "The proposed alternative `&[^0-9[:space:]-]` passes `>& file` and refuses `>&/dev/null`. The pattern reads the word after `>&`, spaces allowed, and passes a digit, a dash or /dev/null."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `RequirementReadOnly` in shuttleengine, met by claudeengine, checked at Start and listed by `shuttleparity.Unmet`.
  The answerer's start refusal names `beam.answerer`.
  Updated the codexengine comments, `PATTERN-engine-parity`, the beam template comment, the overview and the landing summary.
- F2: a refused answerer reply hands the question on with the answer and the refusal.
- F3: new stencils `autonomy-chase-posted`, `autonomy-chase-relayed` and `autonomy-question-narrow`; no instruction asks the orch for its level.
- F4: the three dropped rules are in `autonomy-kind-gate-hold`, and the no-ask line is gone from the overview.
- F5: merge danger is one-way, hub; `lym loom validate-description` passes.
- F6: `TestModule_AnswersAQuestionAtFull` covers the restart settle and the run that left the dobby.
- F7, F8, F10: `offerAnswerer`, `settleAnswerer`, `addForward` and `settleAnswerers`.
- F9: `readOnlyWritePattern`, with rows in `TestRows_PatternsDenyAndAllow`.
- F11, F12: `role-slack.md` and the `buildSettings` doc.

The last gate run, tier1 over the touched packages, passed 5748 and skipped 1.
After it only a comment in `autonomyengine/doc.go` changed.

### Red checks

Each failed with its code broken, and the tree was clean after each restore.

- `TestModule_AnswersAQuestionAtFull`: restart reply missing with settling limited to the starting module; orphaned answerer not stopped or settled with the run-left branch off; no forward with the refused reply dropped again.
- `TestModule_ChaseSaysWhoRelaysAStandingStall`: both levels lacked their rule with the closing rule off.
- `TestModule_RelaysAQuestionThroughTheOrch`: failed with the narrower-reading rule given at every level.
- `TestRunner_Requires`: the ReadOnly start succeeded without the check.
- `TestClaude_Capabilities`: `Supports("read-only")` false without the case.
- `TestCompare`: `Unmet()` empty without the ReadOnly append.
- `TestRows_PatternsDenyAndAllow`: both `>&` file rows passed the guard without the alternative; `>&/dev/null` was refused without its exception.

The escalated forward's narrower-reading assertion is not red-checked on its own.

## Self-check

- fix-consistency, LOW, hand-on causes omit the refused reply: fixed.
- fix-code-correctness, MEDIUM, `>&/dev/null` refused: fixed.
- fix-code-correctness, LOW, no test for the refused answerer reply: fixed.
- fix-proposal, LOW, narrower reading reaches halts: fixed.
- fix-proposal, LOW, an answered forward can be sent again: fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
