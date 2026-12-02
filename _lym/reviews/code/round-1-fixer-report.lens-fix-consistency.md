```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's consistency with its surroundings (lens fix-consistency).

no findings

- **Twin spawn sites:** `mergeresolve.Deps{` and `frictionengine.Deps{` are each built at one production site, and both are now filled. `newResolver` has no test callers, so the signature change breaks nothing. The only remaining production `Role:` assignments without a `RowName` are the three now fixed, plus `testkit/tmuxrec/session.go:54`, a test kit.
- **Parent-Merge caller:** `MergeParent(ctx, landing, row.Name)` in `shedrecipe/entries_dependencyawait.go:83` passes the row's own name as `producer`, so `newResolver(deps, producer, producer)` is correct. I did not confirm that this row's name is literally "Parent-Merge", as the summary says. The code takes `row.Name`, so it records whatever the row is called.
- **New fields:** the new `Deps.RowName` doc comments follow their neighbours' "Told by the caller" or "The caller supplies it" form.
- **Summary list:** the three new bullets in `_lym/landing/summary.md` match the three spawn sites the commit changes.

Calls made:
1. `grep` for `mergeresolve.Deps{`, `frictionengine.Deps{` and `mergeresolve.New(`: to find twin construction sites outside my context.
2. `grep -l RowName`: to list the other files that fill it.
3. `grep` for the `Role:` assignments in the same pass: to find spawn sites that still leave `RowName` empty.
4. `sed` of `entries_dependencyawait.go` plus `git show --stat 3c899dbd8` and a grep for `newResolver(` in tests: to check the Parent-Merge caller and the test callers, and to list the files in the commit.
