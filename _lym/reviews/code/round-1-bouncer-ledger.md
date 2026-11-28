---
round: 1
ledger:
    - key: package-entry-carry-names-no-run
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: bare-reuse-config-key-in-gatecli-comments
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: partly-reused-tier-not-counted-apart
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: ignored-files-do-not-block-reuse
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: inert-carry-named-run-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: not-written-sentinel-stored-as-run-log
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: assembled-pass-names-only-newest-run
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: inert-carry-reuses-other-tree-at-finalize-and-batch
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: gate-carry-rule-sentences-overstate-code
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gatekey-docs-omit-reuse-field
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so every key is new.

The findings cluster around naming the earlier run behind a reused pass:
the package-entry path, assembled entries, the failed record write, the inert-history carry's test
and the rule text that describes them.
The rest cover counting partly reused tiers, config key naming and docs,
and two choices about reuse scope (ignored files, the inert-history carry) that the review leaves to the parent.
