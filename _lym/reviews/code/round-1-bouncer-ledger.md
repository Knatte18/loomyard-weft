---
round: 1
ledger:
    - key: versioncli-missing-from-cli-package-deviations
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: readmitted-declined-hub-loses-packages
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-row-for-gate-slots-capacity-source
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: no-row-for-reapprove-leaving-no-hub
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: slot-read-error-refuses-approve-with-slots-flag
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: foreign-token-refused-only-after-questions
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: approve-help-omits-thread-count-source
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: retired-slots-warning-promises-unreturned-count
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opened eight findings on the peer approve change (hub choice and slot capacity).

The two that keep the loop open are the missing `versioncli` entry in the CLI package-naming deviation list, and the loss of a declined hub's OS packages when a re-approve admits it again. The rest are two missing test rows, a slot-capacity read that can refuse an approval already naming `--slots`, a late refusal of a token from the wrong machine, an incomplete help text and an inaccurate warning.

No key recurs yet.
