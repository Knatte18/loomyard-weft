---
verdict: APPROVED
---

This round reviews an amendment.
Commit 8f154b3 is not an object in this worktree, so I took the change from `_lym/loom/amendment.yaml`.
That file names one decision-record entry: "Card 6 (06-retire-board-server) names the moved test as a Delete and a Create".

Card 6 carries the entry.
It has no `**Move:**` group, its `**Delete:**` list holds `internal/boardserve/owneronly_windows_test.go` (`_lym/plan/06-retire-board-server.md:50`),
and a new `**Create:**` group holds `internal/hubview/owneronly_windows_test.go` (`:54-55`).
Its prose and every other group are unchanged, as the entry says.
In `planparser.CardTargetDirs` (`internal/planparser/targetdirs.go:59-70`), every target of card 6 in `internal/boardserve` now sits in a Delete group.
That directory is therefore `DeleteOnly`, and `CardPackages` (`:103`) leaves it out of the card gate, while `internal/hubview` joins it.
The moved file opens its one test with `tiergate.Require(t, 0)`.
No other card, doc or fixture names either path.

Gate note, raised as no finding:
the baseline `lym loom validate-plan --overlay` with `{}` reports
`create-already-exists/6-retire-board-server[blocking]: Create target "internal/hubview/owneronly_windows_test.go#" already resolves found`.
Card 6's batch is in flight, and the plan gate exempts only done cards (`internal/loomshed/gates_test.go:600-633`).
Commits 68943b6b9 and af739aa1b put the file in place before the amendment.
The arbiter's entry prescribes this exact `Create`, so the gate's refusal and the entry conflict.
The fixer's way out within the checks is likely to depart from the entry's wording, for example by listing the file under `**Edit:**`, so the parent should rule on that departure.

## Rejected

- repo-invariants F1 (BLOCKING, decision: the Create trips `create-already-exists`): `create-already-exists` is a check this round's own gate enforces, and the rubric's Do-not-flag list forbids re-deriving it. The conflict is recorded in the gate note above instead.

## Focus departures

- "Cards 06 to 09 and 12 to 14 are the undone cards: read each Edit and Delete card's claims about who reads or writes the symbols it removes [...]": not driven. The rubric's Amendment section limits this round to the amendment's change and forbids reporting on the settled remainder, and the rubric binds over the directive. The focus file itself asks for this narrowing once the change can be read. `amendment.yaml` and the decision record name the change.
- "Card 06 deletes the board server and its tests: for every test file it deletes or empties [...]": driven only for the file the amendment retypes, `owneronly_windows_test.go`. Its one test moves to `internal/hubview` and stays `tier0`. The rest of card 6 is settled remainder.
- "Cards 12 and 13 against Shared Decision `board-tests-drive-the-board` [...]": not driven; settled remainder outside the amendment.
- "Card 09 (`PATTERN-hub-view` and its scan) and the three PATTERN changes in the overview [...]": not driven; settled remainder outside the amendment.
- "Cards 10 and 11 (done) and their follow-ups 12 and 13 [...]": not driven; settled remainder outside the amendment.
- "Cards 07 and 08 rename and cut `board.html` and the `lym board open` files [...]": not driven; settled remainder outside the amendment.
- "Card 14 (spec and study): settle whether every Decision and Constraint [...] is carried by some card [...]": driven only for the amending entry, which card 6 carries. The other entries are settled remainder.
