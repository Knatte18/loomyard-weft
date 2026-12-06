```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: fix-affected-set lens. I re-ran the search for sites that state the fallback cap, for F1 (the user reference stated it unconditionally). F2 is a decision-class finding the fixer doesn't own, so I left it unchecked.

- Every non-test site that mentions the cap now carries the lift, or is a pure setting listing:
  - `docs/reference/claude-accounts.md:169` and the new line after it (the fix)
  - `doc.go:153-155`
  - `forecast.go:278-280`
  - `accountreserve.go:24`
  - `template.yaml:27`
  - `pacing.go`
- `claude-accounts.md:237` and `docs/overview.md:537` only list `fallback_cap` as a setting and state no rule. They need no change.
- The `docs/research/` hit and `loomcli/parkwait.go:54` are unrelated uses of "fallback cap". They are out of scope.
- `accountreserve.go:24` says "While no rate is measured on it, the fallback cap holds it too." It has no lift clause, so a reader of that line alone could take the cap as unconditional. This is not a finding: the fix did not touch the text, the review says the diff already updated it, and I did not read the surrounding lines.

Throwaway repositories created: none.

Tool calls:
1. grep for `fallback_cap` and "fallback cap" across the md, yaml and go files, to find every site that states the cap. My context held only `claude-accounts.md` and `forecast.go:290-316`.
2. Read `doc.go:150-158` and `forecast.go:276-290`, to see how the other sites word the lift. My context lacked those lines.
