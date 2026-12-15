```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set, scoped to the amendment's change to card 6.

Per change, the affected set and the cards that cover it:

- Card 6's moved test is now listed as a Delete of `internal/boardserve/owneronly_windows_test.go` plus a Create of `internal/hubview/owneronly_windows_test.go`. It used to be a `**Move:**` group.
  - Set: who reads the card's target groups. That is `planparser.CardTargetDirs` and `CardPackages` (`internal/planparser/targetdirs.go:35-77, 94-127`). `internal/boardserve` is now delete-only, so it leaves the card gate's package list. `internal/hubview` becomes a non-Delete Go directory, so it joins the list. This is the outcome the decision record's arbiter entry asks for (`_lym/discussion/decision-record.md:86-88`).
  - Set: other plan files that name the moved path or a Move of it. Only card 6 names it (`06-retire-board-server.md:50,55,88,90`). Card 2's `**Move:**` (`02-hub-board-config.md:7`) is unrelated.
  - Set: repository docs, tests, fixtures and code that name the path. A search finds only the moved file itself, `internal/hubview/owneronly_windows_test.go`. No doc or fixture names the old path.
  - Set: the card's prose. Its `git mv` sentence (`06-retire-board-server.md:88`) stays, which the decision keeps on purpose. The code already holds the move (commits 68943b6b9 and af739aa1b).
  - Covered by: card 6. No member of the set lies outside it.

Findings: none. The amendment forces nothing outside card 6 that card 6 leaves uncovered.

Outside this lens: the handler's `validate-plan --overlay {}` baseline reports `create-already-exists/6-retire-board-server[blocking]` on the new Create target. That is a gate check, so it is the handler's to weigh.

Tool calls:
1. Searched the repository's `.go`, `.md` and `.yaml` files for `owneronly_windows_test`, to find what else reads the moved path. The manifest held only the plan-file grep.
