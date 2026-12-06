---
round: 1
ledger:
    - key: research-preamble-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: no-shared-rig-tier1
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: tier0-move-waived-unrecorded
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
---
Round 1 raised three findings, all open.
F1 maps to `research-preamble-not-updated`: the study's preamble and index entry still say nothing acted on it.
F2 maps to `no-shared-rig-tier1`: the landing and orch-mail tests each build their own rig instead of subtests over one.
F3 maps to `tier0-move-waived-unrecorded`: the tier0 move is waived in the summary with no recorded ruling, so it waits on the parent.
