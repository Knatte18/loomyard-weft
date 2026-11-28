---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The wire refusal carries the proposed two branches, but the generic branch reads \"fix batcher.yaml, or webster.batch_profile where it names no profile\": the proposed \"fix webster.batch_profile or the batcher.yaml profile it names\" misdirects on a batcher.yaml that does not parse, which reaches the same branch through batcher.Named's load."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "A module list on the Blast radius line is refused by internal/summaryparser, which wants one word (description.go:61, description_test.go:277). The line reads hub and the modules are listed in the sentence below it."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "A webster.batch_profile naming no profile cannot reach the Preflight closure from config seeded before wire, since wire itself refuses it (F2). The row removes the profile from batcher.yaml after wire instead; the unknown name at wire has its own row."
  - id: F7
    disposition: fixed-differently
    reason: "The proposed file label would also reword the \"did not load\" and \"could not be read\" messages that other rows of TestPersistentPreRunE_BatcherSelection pin. The label stays batcher.yaml and only the invalid-content way forward also names webster.batch_profile."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- F1: `batcher.ChoiceKeyNames` renders the two implementer keys; `activeInstead` and `batchifierWayForward` use it.
- F2: `wire` ends a `batcher.Named` error in a way forward.
- F3: `weaver.yaml` loads at wire with the `lym config weaver` way forward, and the Preflight closure only resolves the two captured profiles.
- F4: `_lym/landing/summary.md` widens the Merge danger section, states the older-binary effect and records the wire-time `weaver.yaml` refusal (uncommitted, as `_lym` is the loop's).
- F5: `TestLookup_BatcherRetiresActiveAndChecksEveryProfile`.
- F6: `TestWire_BatchProfileFaults`.
- F7: `configLoadError`'s invalid-content way forward for `batcher.yaml` also names `webster.batch_profile`.
- F8: reworded the listed sites, plus `internal/webstercli/rebaseline.go`'s help text, which held the same wording.
- F9: a run-settings row for `batcher.active`.
- F10: the Weaver Stuck reason's way forward is asserted literally.
- F11: the Preflight expected reasons are literals.
- F12: `TestWire_DefaultConfig` and `TestWire_StandaloneMode` assert the `wide` batchifier.
- F13: a `TestNamed` row for `active` in the local file.
- F14: `RetireActive` says a non-scalar value was one, with a row.
- F15: removed the duplicate row; the commit carries its `Loosened-Check` line.

Verification: `lym gate test --tier 0 --tier 1` over `batcher`, `configreg`, `loomcli`, `loomshed`, `preflightshed`, `webstercli` and `websterengine` passed before the fix commits.
After the self-check changes it passed again over `loomcli`, `webstercli` and `websterengine`.

A later check of the round's comments found wrapped or over-long lines in `batcher/reinterpret.go`, `loomcli/wiring.go`, `loomcli/wiring_test.go` and `preflightshed/doc.go`.
They are rewritten as one sentence per line in a commit of their own, with no code change.
`lym gate test --tier 0 --tier 1` over `batcher`, `loomcli` and `preflightshed` passed on that state.

## Self-check

- fix-consistency, MEDIUM, summary `## Tests` still named the removed row: fixed.
- fix-consistency, LOW, Preflight batcher comment in `wiring.go` claimed a Webster profile fault reaches the first row: fixed.
- fix-consistency, LOW, test text still said "active batchifier": fixed.
- fix-code-correctness, LOW, the batcher way forward misdirects when the fault is neither the key nor the profile: fixed differently (reworded in `loomcli` and `webstercli`; an unreadable file at wire still reads "fix batcher.yaml" rather than a transient clause, and the printed cause names the read failure).
- fix-affected-set, LOW, test text still said "active batchifier": fixed, merged with the fix-consistency entry.
- fix-proposal, LOW, Preflight batcher comment: fixed, merged with the fix-consistency entry.

## Disputed

None.

## Deferred

None.

## Rulings

None.
