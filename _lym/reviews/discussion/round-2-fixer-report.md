---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made all eight changes the fix names, with two departures. The D4 warning names one `--unset` per held key (`--unset accounts --unset account_pins`), since `--unset` is repeatable (internal/configcli/doc.go:62), where the proposed criterion wrote `--unset accounts account_pins`. Constraints bullet 4 now lists D6 in place of D4, since D4 no longer adds a refusal."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Made the proposed D9 change, but its criterion covers more than the tackler. internal/shedarbiter/call.go:167-168, internal/dobbyengine/describe.go:279, internal/dobbyengine/tidy.go:288 and internal/gatefixer/await.go:79-104 also stop a strand on a deadline of their own. D9 names those callers, and the criterion pins each one. D9 also states that the run records its wait where a caller can read it, which the extension needs."
---

# Round 2 fixer-report

## Changes

- F1, `decision-record.md`:
  - The new map is `claude.registered_accounts` in Scope, D1, the D4 heading and body, D5, D8 and D10. A D4 sentence says this is the list the added entries call `claude.accounts`.
  - D4 retires the old `accounts` and `account_pins` as `CategoryMachine` `RetiredKeys`, which read as absent. The load warns once per process for each file and key set, naming `--unset` for each held key, and the launch goes on.
  - Also changed: D4's Rationale, D5's older-build sentence, Constraints bullets 2 and 4, the Auto-mode D4 assumption, and the D4 criterion. Open risks is `- None.`
  - Reviewer's unverified fact, checked: `load` (internal/configengine/config.go) stacks the layers and prunes only through `warnUnknownKeys`, which skips the machine layer. The claude `Config` decode is a non-strict `yaml.Unmarshal`. So an admitted retired key reaches the resolved document and is ignored.
- F1, `support-log.md`: Q11 is resolved by the added entry, and Q5 is updated. A Round 2 section records this round.
- F2, D5 and D6: every launch checks a numbered account its row names against the hub's list. In the prime and a beam, the check reads the row D6 leaves. A fixed row on a dropped number is refused with D5's ways forward, and an `auto` row re-picks. D6's `auto` keep holds only while the hub lists the account, and D6's Rationale and support-log Q4 match. Criteria were added to D5 and D6.
- F3, D9: the run records its usage-limit wait. Every caller with its own deadline extends that deadline by the wait before each check that stops the strand, re-entry included. D9 names those callers. A tier0 criterion covers `sheddriver`, `shedarbiter`, `dobbyengine` and `gatefixer`.

No test was added or changed. The target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW, the added entries use the old key name: fixed-differently. D4 maps the added entries' `claude.accounts` to `claude.registered_accounts`. The parent's entry text is left as written, since it is the parent's record.
- fix-consistency, LOW, D6's Rationale and support-log Q4 are stale on the `auto` re-pick: fixed.
- fix-claims, MEDIUM, the gate fixer's await is missing from D9's caller list: fixed. It is added to the list and to the criterion.
- fix-proposal, MEDIUM, the row check would refuse a `default` row: fixed. The check covers numbered accounts only.
- fix-proposal, LOW, the warning would repeat on every load: fixed. It is logged once per process for each file and key set.
- fix-way-forward, MEDIUM, the row check runs before D6's rewrite and loops: fixed. In the prime and a beam, the check reads the row D6 leaves.

## Disputed

None.

## Deferred

None.

## Rulings

None.
