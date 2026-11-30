---
round: 2
ledger:
  - key: set-non-text-value-retagged-truncates-int-key
    rounds: [1]
    status: resolved
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: setvalues-existing-str-tag-blocks-boolean-set
    rounds: [1]
    status: resolved
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: setvalues-tag-fallback-untested
    rounds: [1]
    status: resolved
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: yaml11-bool-spellings-land-on-bool-keys
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: per-name-entry-leaf-docs-claim-template-tag
    rounds: [1]
    status: resolved
    class: consistency
    severity: LOW
    fix: mechanical
---
The findings all concern how a set chooses the YAML tag of the value it writes.

- The wide tag fallback, the text leaf that stayed text, the untested fallback path and the per-name doc sentences are resolved as of round 2.
- YAML 1.1 boolean spellings now land on boolean keys.
  Round 2 proposes accepting that and saying so in the change description, with the code left as it is.
