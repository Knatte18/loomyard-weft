```yaml
lens: fix-affected-set
outcome: reported
```

The fix covers every member of each set I searched. No findings.

- **F1, farm language callers:** `farmLanguage(` has five call sites, all passing the config: `farm.go:139`, `farmchoice.go:245` and `:303`, `farmroute.go:166`, `:359` and `:507`. No `farmLanguages` reference remains.
- **F1, language literals in gatecli:** the only hits are scoper-name text in refusal messages. I found no other production site that branches on a language literal outside the table. `planparser/verifymodule.go:192` has `case "go":`, but it is outside this finding's set and I did not check what it switches on.
- **F5:** `no red-first mode` and `RedFirstUnsupported` no longer appear in `docs`, `internal` or `pattern`.
- **F4:** the shared-build bullet and the field comment now agree, and no other prose states `red_first_shared_build` as behaviour the gate performs.
- **Left unchecked:** whether every other test config with `Scoper: "go"` also sets `Languages`, such as `tiers_test.go:27` and `cardtiers_test.go:45`. The fixer's gate run of the three packages passed, which covers it.

Tool calls (1, no throwaway repositories created):
1. A combined grep for `farmLanguage` callers, language literals, old red-first wording and shared-build wording. The fixer's context holds only the edits it made, not the repository-wide search results.
