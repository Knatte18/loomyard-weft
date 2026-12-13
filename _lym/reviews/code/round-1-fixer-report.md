---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The constant and the home-store path are deleted, not replaced with tenter.ApprovalStorePath(): the seam of F2 leaves no use of the account's store, so the proposed import has nothing to serve."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "There is no removal left to verify. In place of the proposed stat of the derived entry, the test fails when the approval did not create the stamped store directory, which is what catches a -X stamp that names no variable."
  - id: F4
    disposition: fixed-differently
    reason: "No C-c was added. The store now lies under the test's own directory, whose removal is registered first and so runs after the hermetic tmux server is killed, so a late approval write cannot outlive the cleanup."
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

All in `internal/creelcli/smoke_broker_test.go`.

- **F1–F5** (commit `1b807fc60`):
  `newBrokerHub` builds `lym` with `lymbin.BuildWithLDFlags`, stamping both of tenter's approval store overrides to `approvals` under the test's `/var/tmp` directory.
  `approveTenter` drops the home-store path, the read-only-home skip, the entry removal and `approvalEntryPath`, and checks that the stamped store exists after the approval.
  The comment on the typed approve line no longer ties the store to the seeded `HOME`.
- **Self-check follow-up** (commit `6eda79e2e`):
  the stamped build moved ahead of the `HOME` change, and the skip message and comment now name the approval store.
- **Change description:** `_lym/landing/summary.md` rewritten for the seam, and it passes `lym loom validate-description`.

The unverified points of F2's `fix` were settled by running the test on this machine, where it passed (the farm host skips it for lack of Landlock).
tenter accepts the store at that place, and every store reader the test reaches runs the stamped binary.
The run took about five minutes, inside the tier's time limit.
F4's unverified C-c point does not apply, since no C-c was added.

### Red-check

The store-exists assertion was checked by stamping `cli.approvalStoreForTests` to `<store>-broken`.
The test ran in tier 2 and failed with `tenter approve wrote no approval into the test's store`.
The stamp was restored before the commit.

### Leftover directories

My first two local runs, made before commit `6eda79e2e`, each left a module cache under `/var/tmp`; I removed both (`lym-broker-633994906`, `lym-broker-3486584510`).
The run after the build moved left none.

Three more remain and were not touched: `/var/tmp/lym-broker-1722928316`, `/var/tmp/lym-broker-2391475276` and `/var/tmp/lym-broker-2853166908`, about 195 MB each.
Their times match tier 2 runs of this test that this session did not start.
The account's real approval store also holds entries from 2026-12-13 whose directories name this test; their times do not match my approvals, and I left them.
Removing a leftover directory needs `chmod -R u+w` first.

## Self-check

- fix-code-correctness, BLOCKING (the stamped build under the seeded `HOME` leaves a module cache): fixed.
- fix-proposal, BLOCKING (the same defect): fixed, merged with the above.
- fix-code-consistency, LOW (skip message and comment omit the approval store): fixed.

## Disputed

## Deferred

## Rulings
