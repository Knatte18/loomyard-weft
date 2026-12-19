---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The decide flow moved to a new tier1 test in internal/relayengine that passes each call to the built lym over a real hub pair, not to internal/beamcli: runLymVerbAs refuses a test binary, so dobbyRelay's own Verb seam cannot run there."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The unknown outcome is told apart as proposed. The refusal wording was not kept, since lym loom decision add can answer ok: false after it appended the entry (internal/loomcli/decision.go:1047-1049), so it now claims nothing about the record."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The overview names the relay's answerer for No test seam only; the proposed line gave it No bug fixed too, which contracts/specs/loom-discussion-spec.md:153-154 gives the parent alone."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed line was longer than the comment line limit, so the two sentences were rewritten with the same content."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1 (fixed differently): removed `decisionAdds` from `internal/relayengine/answerer_test.go`.
  Added `TestRelay_RecordsTheAnswerersDecision` in `internal/relayengine/answererdecide_test.go`, and `gitkit.HermeticGitEnv()` in the package's `TestMain`.
  The refusal is the real verb's, provoked by a run standing at a running `Discussion-Write`.
  Red check: dropping `It rests on: ` from the rationale failed the test on the recorded call's arguments.
- F2: `answererCallerRefusal` returns its own refusal when the beam chain does not read, with a row in `TestDecisionVerb_Refusals`.
  Red check: returning `decisionParentUnresolved` again failed that row on both wanted strings.
- F3 (fixed differently): `addDecision` reports an unanswered call apart from a refusal.
  The decide test drives the unanswered case with a child timeout too short to start the child.
  Red check: reporting the unanswered call as answered failed the test on that case's forward.
  The refusal wording changed after the self-check; its test row expects the new text and was not red-checked again.
- F4: the run-calls spec names both restricted `--by` labels.
- F5 (fixed differently): `docs/overview.md`.
- F6 (fixed differently): `internal/shedrecipe/doc.go`.
- F7: moved the answerer sentence in `pattern/PATTERN-run-relay.md`.
- F8: `_lym/landing/summary.md` blast radius is `loom`.
  In the same file, updated the hand-on bullet for F3 and the hand-check note, which named the removed stand-in.
  `lym loom validate-description` passes.

## Self-check

- fix-code-correctness, LOW, refusal wording claims the entry is not recorded: fixed with own change (neutral wording).
- fix-code-correctness, LOW, `addDecision` comment says the verb ran: fixed as proposed.
- fix-code-consistency, LOW, overview gives the answerer `No bug fixed`: fixed as proposed (the overview wording is limited).
- fix-proposal, LOW, same as the first correctness finding: merged with it.

## Disputed

## Deferred

## Handed to the parent

## Rulings
