---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, F2, F4 (commit `8f8c83edc`, one group: all change `internal/tenting/agentpolicy_test.go`):
  - `internal/tenting/export_test.go` exports `GrantsFileName`; the test declares `agentPolicyPath` as `filepath.Join("agentpolicy", tenting.GrantsFileName)`.
  - `TestAgentPolicy_MatchesTenterLymAgentTestData` decides on `reflect.DeepEqual` over the whole `tenter.Policy`.
    The section loop only names differing sections, and a failure with no differing listed section says a field the list does not name differs.
  - The failure message prints each section through `indentedJSON` (`json.MarshalIndent`, `t.Fatalf` on a marshal error) instead of `%+v`.
  - Red-check: I changed `DISABLE_AUTOUPDATER` to `"0"` in `internal/tenting/agentpolicy/grants.yaml` and ran `lym gate test --tier 1 ./internal/tenting`.
    `TestAgentPolicy_MatchesTenterLymAgentTestData` ran and failed with the JSON of the `env` section.
    I restored the value, and `git diff --stat` printed nothing.
- F3 (commits `777892f19`, `203277676`): `docs/tenter-network.md` says the block's `env` and `network` entries merge into those sections of the shipped agent policy once it is copied into `_tenter/`.
  The second commit adds a line to skip the block's `placeholders` key, since the shipped policy declares `account_dir`; a self-check fork found the first wording left that duplicate-key trap.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-code-consistency: LOW, `docs/tenter-network.md` leaves the block's `placeholders` key unmentioned — fixed as proposed (`203277676`), after reading the shipped policy at `internal/tenting/agentpolicy/grants.yaml:35`.
- fix-proposal: LOW, same `placeholders` finding — merged with the one above, fixed.
- fix-proposal: LOW, "merge into" does not say whether the block's `env` values replace the shipped ones — fixed differently: no change, since the block's `<port>` values are filled by hand to match the shipped policy and the sentence names the sections they belong to.

## Disputed

None.

## Deferred

None.

## Rulings

None.
