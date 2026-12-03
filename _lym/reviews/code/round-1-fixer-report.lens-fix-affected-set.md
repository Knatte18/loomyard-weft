```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over the F3, F4 and F5 fixes.

Unchecked findings: none among the fixed ones (F3, F4, F5). F1 and F2 are decision-class, left to the parent, and were not swept.

no findings

- F3: the "checked against" search finds only the reworded comment at `internal/beamcli/dobbyintake_integration_test.go:101` among the searched sites. The line number differs from the review's :137, but it is the same comment.
- F4: the intake rows are `mail-board.md:132-133`. Line 133 now reads `real`, and the searched docs hold no other row or cross-reference to the `List` closure.
- F5: no "unchanged" or "returns is" claim remains in `_lym/landing`. The `unrecordedOpenIssues` doc comment at `dobbyintake.go:69` makes no claim about ordering.

Tool calls:
- grep over `docs`, `internal/beamcli` and `internal/dobbyengine` for the intake names and "real-GitHub": my context lacked other sites that cite these.
- grep over `_lym/landing` and the two beamcli intake files for "unchanged", "returns is" and "checked against": my context lacked a search for leftover copies of the old claims.
