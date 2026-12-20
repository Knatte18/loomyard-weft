---
round: 1
ledger:
    - key: readonly-session-allows-quarry-move
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: move-same-file-detected-by-string
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: move-self-glyph-panic
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: move-grouped-or-multiname-declaration-fragment
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: move-write-truncates-destination-on-failure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: move-refused-leaves-directories
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: move-malformed-destination-line-creates-file
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: linemove-cut-leaves-extra-blank-lines
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-quarry-entry-says-read-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: linemove-added-break-lf-in-crlf
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: edit-rule-omits-within-file-move
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: verbs-test-header-stale-for-move
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised thirteen findings, all open, on the new `lym quarry move` verb and its surroundings.
The gating ones are the read-only shell-guard row letting the verb write, loss of the block when one file has two spellings, a panic on a self glyph, and fragment moves of grouped or multi-name declarations.
The last of these changes which glyphs the verb accepts, so its fix needs a fresh review.
The rest are local corrections to the verb's write and refusal paths, the line-cutting package, and the docs and text that describe the verb.
