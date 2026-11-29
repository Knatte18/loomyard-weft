---
round: 1
ledger:
    - key: verify-parser-positional-on-interleaved-gate-log
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: verify-parser-cross-package-flag-leak
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: verify-gate-empty-output-across-ok-line
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: change-description-understates-parser-reach
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: failbatch-fixture-no-git-guard
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open.

The main one is that `ParseVerifyRun` still parses by position, where the answer key asks for identities taken from a source that survives interleaved output.
On the gate's log it names the parent test with no message.
Two further findings follow from the kept block: flags and headers crossing between failing packages,
and the loom verify gate's `outputAboveHeader` returning empty output across another package's `ok` line.
The change description names a narrower blast radius than the parser's consumers.
The git-free `failBatchFixture` has nothing that fails if the test reaches git again.

The review rejected a request to build a real repository for that fixture.
