---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed accept choice rests on a typed bool loader being the reader, but internal/configreg/settinglookup.go decodes the resolved config into map[string]any, where a written `yes` is a string: askParentSetting (internal/loomcli/parentseatwiring.go) reads it as false and a bare entry gate (internal/shedbuild/entrygate.go) errors, while the write check passes. Took the other choice the prior finding offered, so scalarSetTag keeps !!bool for these spellings and the write is refused."
---

# Fixer report, round 2

## What changed

- **F1, fixed differently.**
  Not made: the review's proposed change, which left `internal/yamlengine/set.go` as it was and documented the spellings as accepted.
  Made:
  - `scalarSetTag` keeps a `!!bool` tag for the YAML 1.1 boolean spellings.
  - The doc comments of `SetValues`, `scalarSetTag` and `SetSparse` state it.
  - `TestSetSparse` gains a row for `yes` on a boolean template leaf, and its doc comment names the exception.
  - `_lym/landing/summary.md` states the behaviour under `## Change`, `## Design decisions` and `## Tests`.
    The reviewer's complaint that "a value no key takes is still refused" omitted these spellings no longer applies, so that clause keeps its original wording.
  - Commit `17931a10c`.

Verification: `lym gate test ./internal/yamlengine ./internal/configcli` ran tier0 with 484 passed, 0 failed, 2 skipped.
`lym loom validate-description` is clean.
The new row was not run against the old code.

## Self-check

The forks checked the first form of the fix, which was the review's proposed wording in the change description.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set, BLOCKING (map-decoding readers do not read the accepted spellings as booleans): fixed as proposed, by its second option, keeping `!!bool`.
- fix-proposal, BLOCKING (the same defect): fixed as proposed.

No fork checked the final code change.
The fix-proposal lens reports making one tool call over its cap.

## Disputed

None.

## Deferred

None.

## Rulings

None.
