---
round: 1
ledger:
    - key: research-study-outcome-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: unpushed-assertion-silent-without-upstream
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised two findings.

- `research-study-outcome-not-updated` (F1): the study `docs/research/area-trial-lyt-steps-4-7.md` and its entry in `docs/research/README.md` still say nothing has acted on the other findings, although this change acts on the config write blocked on the records push lock.
- `unpushed-assertion-silent-without-upstream` (F2): `assertBoardCommitUnpushed` in `internal/configcli/configcli_integration_test.go` returns early when the Bolt checkout has no upstream.
  The reviewer did not verify whether the fixture's branch has one.

The reviewer found no defect in lock scope, the preset code and test removal, coverage of the changed path, the config-write entry points or the merge-danger claim.
