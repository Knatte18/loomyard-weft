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
  - id: F5
    disposition: fixed-differently
    reason: The three rows carry exact error literals taken from a run, not prefixes, because the test table compares messages exactly; three more rows (empty model entry, timeout below 1, non-mapping area) and a null-timeout row were added for F4 and F9.
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `internal/gateslot/reinterpret.go` gains `RiskProfileSettingsReinterpretationID` and `FlagRiskProfileSettings`, which flags each non-empty, non-null `gate.risk.high_profile` and `low_profile` with its way forward and rewrites nothing.
  It is registered after the OwnScope entry in `internal/configreg/configreg.go`, and `TestFlagRiskProfileSettings` and the configreg ID-list test cover it.
- F2: `codeKeyPath` returns `FullKeyName(segmentKey(areaCode, leaf))`.
- F3: the risk comment in `internal/gateslot/template.yaml` names the four keys in full.
- F4: `checkLaidCodeModels` skips an unset reviewer or fixer list and refuses every entry of a set one, an empty entry included.
  `ApplyCodeProfile` refuses a laid `review_parent_timeout_min` below 1 when the block holds a non-null value for it.
  Rows were added to `TestApplyCodeProfile`.
- F5: six refusal rows and a null-timeout row in `TestApplyCodeProfile`.
- F6: `internal/runprofile/doc.go` says settings, every `loom.code` key of the block.
- F7: `_lym/landing/summary.md` says `one-way`, and its design decisions now describe the refusal rows and the reinterpretation; `lym loom validate-description` passes.
  The file sits under `_lym` and is not committed by this round.
- F8: the four sentences in `internal/loomcli/doc.go` say settings.
- F9: `ApplyCodeProfile` refuses a `loom.code` value that is neither null nor a mapping, naming `loom.code` through `FullKeyName`.
- Self-check follow-ups: `docs/overview.md` says Code-Review settings, `ApplyCodeProfile`'s doc names every refusal, and a null profile value is not flagged.

Red-check: `TestApplyCodeProfile/an_unknown_key_is_refused` was run with `decoder.KnownFields(false)` and failed; the code was restored.
Not red-checked: the empty-entry, timeout, non-mapping, null-timeout and `FlagRiskProfileSettings` rows.
They were run green only; each depends on the line it covers, which was not broken.

Gate: `lym gate test` over `internal/loomengine`, `internal/gateslot`, `internal/configreg`, `internal/loomcli` and `internal/runprofile` passed at tier0 before the self-check follow-ups; the three packages with follow-ups passed again after.

## Gate findings repair

The gate refused the round for five comment lines that wrapped or ran to 120 characters, in `internal/gateslot/reinterpret.go`, `internal/gateslot/reinterpret_test.go`, `internal/loomengine/codeprofile.go` (two) and `internal/runprofile/doc.go`.
Each is now one sentence per line and under the limit, in a separate commit.
`lym gate test` over `internal/loomengine`, `internal/gateslot` and `internal/runprofile` passed at tier0 after the repair.

## Verify failure in the gate queue test

The verify run failed `internal/gateslot` `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` (`priority_test.go:190`) at tier1:
the queue directory still held a waiter ticket, `0-2358645-9.lock`, after the waits ended.
No change was made for it.
This round's gateslot changes are `FlagRiskProfileSettings`, its test and comment lines, none of which touches the queue, tickets or locks.
The test passed in three further tier1 runs of the same test, so it fails only under load, a race in the waiter cleanup that the diff does not reach.
What would close it: someone owning the queue code makes the cancelled waiter's ticket removal finish before `Acquire` returns, or the test waits for the queue to drain.

## Self-check

- fix-consistency, MEDIUM: the summary's "no message test per refusal" line contradicted the new rows — fixed.
- fix-consistency, LOW: `docs/overview.md:1042` still said budget — fixed (fix-affected-set, LOW, same site).
- fix-consistency, LOW: `ApplyCodeProfile` doc omitted two refusals — fixed.
- fix-code-correctness, LOW: a null `high_profile` or `low_profile` was flagged as a profile named "null" — fixed.
- fix-proposal, LOW: a null `review_parent_timeout_min` was refused over a zero layered value — fixed.
- fix-proposal, LOW: the flag fires for a profile holding only the bounce budget — disputed, `every fix worse`: the rewrite sees only the gate.yaml bytes (`internal/gateslot/reinterpret.go`, `FlagRiskProfileSettings` signature) and cannot read the profiles module.
- fix-code-correctness noted the known-fan list in the fan row as brittle, not a defect — no change.
- All four forks returned a report.

## Disputed

- fix-proposal LOW on `FlagRiskProfileSettings` flagging a bounce-budget-only profile: ground `every fix worse`, evidence `internal/gateslot/reinterpret.go` (the Rewrite sees only the file's bytes).

## Deferred

None.

## Rulings

None.
