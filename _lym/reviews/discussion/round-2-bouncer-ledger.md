---
round: 2
ledger:
    - key: d6-landingshed-flows-no-reachable-deps
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-kept-fakes-false-premise
      rounds:
        - 1
      status: resolved
    - key: overlap-fixture-pair-add-followup-push-destination
      rounds:
        - 1
      status: resolved
    - key: d7-gitrepo-builder-cap-false-reason
      rounds:
        - 1
      status: resolved
    - key: d8-d9-test-count-rises-before-deletions
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: d9-criterion-redundancy-line-is-stderr
      rounds:
        - 1
      status: resolved
    - key: d3-fabricengine-rule-moves-left-to-plan
      rounds:
        - 1
      status: resolved
    - key: d11-kept-for-tests-stand-ins-marked-done
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: wait-for-testtiming-redundancy-memory
      rounds:
        - 1
      status: resolved
    - key: d2-d3-move-lists-name-pure-rules
      rounds:
        - 1
      status: resolved
    - key: d4-misquotes-stand-ins-pattern-git-output
      rounds:
        - 1
      status: resolved
    - key: d8-git-calls-field-unpinned
      rounds:
        - 1
      status: resolved
    - key: notes-verifygate-file-contradicts-d5-package
      rounds:
        - 1
      status: resolved
---
Round 2 closed ten of the thirteen round 1 keys. The two run-parent questions (the push-destination overlap and the wait for the redundancy memory fix) are answered by arbiter entries under `Added after Discussion`.

Three keys are open:

- The landingshed local-landing flow (BLOCKING). The round 1 ledger had marked this key resolved; the fresh review reopens it. The batch and narrowed-gate part holds. The remaining gap is that loomcli's landing seam mixes exported and unexported calls and starts a pusher process, and that the flow names no VerifyCommand or bound for its gate pass.
- The test-count raise (MEDIUM): subtest calls and the new `internal/landingcore` package are not covered.
- The kept stand-ins (MEDIUM): `fakeSubstrates` is kept for a test that does not use it, and other stand-ins are listed under the wrong files. This finding carries the round 1 key on stand-ins kept for tests; it touches D4 as well as D11.

The review rejected one point without raising it, which the run's parent may still want to weigh: the gitrepo card works from the files of commit `7fb00112a`, which is not an ancestor of HEAD, so the landing's merge of main would meet both edits.
