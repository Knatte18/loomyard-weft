---
dispositions:
  - id: F17
    disposition: fixed-differently
    reason: "Cards 25 to 29 are inserted as the finding's fix asks, but its line floors are not absolute. The saving behind them is unverified, so a card whose keep rules do not allow its floor records the shortfall and deletes no rule's last holder. The entry's own bar (total test lines below 59900) is what card 29 enforces, stopping to report to the run's parent when it is missed."
---

# Plan fixer report, round 3

## Changes

F17's premise holds: the Card Index ended at card 24, and the four package counts sum with the other three to 63520 against 59900.
`lym loom insert-card` added cards 25 to 29, and `lym loom validate-plan` passes.

- Cards 25 to 28 are the second cuts of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo`, each with the entry's keep rules (1) to (5), a line floor, what stays, the builder cap, the places naming a deleted test and its figures-file part.
- Card 29 measures again and states the total against 59900.
- Card 28's floor rises to what cards 25 to 27 left of 3621, so it lists all three under After.
- Cards 25 and 28 list under Uses the seam tests `validate-plan` requires.

Fixed differently: each floor has a shortfall clause, as the disposition states.
The floors and the candidate tests' savings stay unverified; no card's test bodies were read check by check.

No test was added or changed, so none was red-checked.

## Self-check

- fix-consistency, MEDIUM, "drop the mention" could delete an inventory row D11 keeps: fixed as proposed (cards 25 to 27 restate D11's row rule).
- fix-consistency, LOW, "rows the card adds" against "existing row": fixed as proposed (cards 25 to 28).
- fix-claims: no findings.
- fix-proposal, MEDIUM, the same inventory row defect: merged with the first fix-consistency finding.
- fix-affected-set, MEDIUM, `cmd/lym/cwdmutation_test.go` lists `internal/fabriccli/cli_test.go`: fixed as proposed (card 27 edits `cmd/lym#cwdMutationSubjectFiles` and its watch line).
- fix-affected-set, LOW, deleted test file names were not searched: fixed as proposed (cards 25 to 28).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
