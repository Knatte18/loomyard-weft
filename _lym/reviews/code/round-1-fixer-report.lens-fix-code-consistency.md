```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for sibling/doc agreement with the F1 and F3 premises.

No findings.

- F3 set (docs that say "later named card"): the search for `later named card` found no other site. `internal/gatecli/doc.go:230` was the only one.
- F1 set (docs on the "removed file takes away the directory" wording): `internal/planparser/targetdirs.go:146-147` says a target "an earlier card writes and a later card deletes or moves away is then gone". That wording is shape-neutral and still agrees with the new `refRemovesDir`. No other doc or comment repeats the old "once that directory holds nothing else" condition.
- Dropped `isFile` use: `refRemovesDir` now discards `RefScope`'s second result. No other caller was touched, so there is nothing else to re-check.
- Unchecked sets: I did not check whether a test or doc outside `internal` and `docs` mentions `refRemovesDir`. It is unexported, so only its own package can call it.

Throwaway repositories created: none.

Tool calls:
1. grep for `later named card`, `later card`, `takes away the directory`, `holds nothing else` and `refRemovesDir` across `internal` and `docs`, excluding `_test.go`. My context lacked any search for other docs that restate these phrases.
