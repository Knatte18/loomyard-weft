---
round: 1
ledger:
    - key: set-non-text-value-retagged-truncates-int-key
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: setvalues-existing-str-tag-blocks-boolean-set
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: setvalues-tag-fallback-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: yaml11-bool-spellings-land-on-bool-keys
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: per-name-entry-leaf-docs-claim-template-tag
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 findings all concern how a set chooses the YAML tag of the value it writes.

- The tag fallback in `scalarSetTag` is wider than refusing nothing a loader misreads: a fraction on an int key now lands.
- On the `SetValues` path the tag comes from the existing file, so a level once written as text stays text.
- That path's tag fallback has no test row.
- Whether YAML 1.1 boolean spellings should keep being refused on bool leaves is an open choice.
- Doc sentences on per-name entry leaves still describe the template entry's tag.
