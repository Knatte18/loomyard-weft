```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each finding's set search on the fix-round changes.

- **F1:** no bare claude.pacing keys remain in `docs`. No findings.
- **F2:** only the constant declarations in `forecast.go:20-21` still hold the literals. No findings.
- **F3:** no `reserveLaunch` and no "writes a reservation" text remain in `internal`, `docs` or `_lym/landing`. No findings.
- **F4, F5, F7:** no "quota would go unused" or "unused first" text remains. No findings.
- **F6:** I did not search for other passages that order the dobby and orch lines. The fix covers the two places the review named. Unchecked.
- **F8, F9, F10, F12:** their premises are not sets. Unchecked.
- **F11:** one sibling site was missed.

**LOW** — `internal/beamcli/cli.go:66`, "All but "status", which changes nothing, refuse once "lym beam ready" has…".
- This is the beam command's top-level help. It still says `beam status` changes nothing, while the fix changed the status doc comment (`doc.go`) and the status help (`cli.go:368`) to say it writes the registry seed and a usage record take.
- The `docs/overview.md:961` hit is the hibernate verb's `status`, so it is unrelated.

Tool calls:
1. One batched `grep` over `docs`, `internal` and `_lym/landing` covering F1, F2, F3, F4/5/7 and F11. My context lacked the post-fix state of those trees.
2. `sed -n 955,962p docs/overview.md`, to tell which `status` the hit at line 961 describes. My context lacked that text.
