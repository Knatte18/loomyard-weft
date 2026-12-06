---
round: 2
ledger:
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
    - key: no-shared-rig-tier1
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: tier0-move-waived-unrecorded
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
---
Round 2 resolved the research preamble finding: the report's preamble and the index entry now agree.
The shared-rig fold is built, but its re-measure is not: the final tier1 rows came from farm runs without `-count=1 -v`.
The review's F1 maps to `no-shared-rig-tier1`, reopened, and the fix is a local re-run plus a summary edit.
The review's F2 maps to `tier0-move-waived-unrecorded`: the parent ruled it in scope, and the code still moves nothing to tier0.
