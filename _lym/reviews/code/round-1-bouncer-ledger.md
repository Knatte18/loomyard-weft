---
round: 1
ledger:
    - key: handpush-no-dry-run-negates-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: handpush-resolves-refs-again-after-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: private-key-body-under-unchanged-header
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: token-patterns-miss-current-github-slack-formats
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: refused-records-tag-blocks-remote-teardown
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: handover-prime-refusal-skips-pair-push
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: broadsync-hand-push-assertion-cannot-fail
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: outside-hub-refusal-names-ineffective-fixture-key
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: records-board-refusal-way-forward-not-actionable
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: handpush-sources-never-read
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: second-remote-unchecked-bound-undocumented
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gitattributes-hides-text-from-scan
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: handpush-dry-run-rejection-names-no-ref
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: shellguard-dir-value-passes-hand-push-row
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gitrepo-package-doc-stale-for-pushargs
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: clone-seed-push-unnamed-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: allowpush-exemption-rule-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: refusal-article-a-anthropic
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: remotewarp-test-row-quotes-raw-push
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened 19 keys.
The blockers are two faults in the push by hand (a negatable dry run, refs resolved again after the check) and a private key that passes when only its body is added.
The gating MEDIUM keys cover token formats, a refused records tag, the hand-over's push order, and two refusal texts whose steps do not work or are unclear.
