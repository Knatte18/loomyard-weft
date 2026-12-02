```yaml
lens: fix-affected-set
outcome: reported
```

**Findings:** no findings.

Per finding, each set re-searched with one call:
- **F1 (consumers of the legacy value):** The consumers are `hubgeom/engineworktree.go:57`, `hubgeom/beammodes.go:187` (`readBeamSetting`) and `boardcli/accountlisting.go:76`. All three take the decimal text without assuming a letter. `hubgeom/accountletters.go:105` reads the raw value and counts only `AccountFormLetter`, so it is unaffected. The tests that write numeric account values are `engineworktree_integration_test.go` (updated) and the `dobbyengine` `tasksetting_test.go` rows (updated). The `dobbyengine` `config_test.go` rows and the `boardcli` tests assert only acceptance or refusal. None of them expects a letter from a number.
- **F2 (module name literal):** The remaining `"claude"` literals name the engine, the CLI command or model aliases, not the config module. The one exception is `shuttleengines.go:73` (`Name: "claude"`), a registry entry for the engine. I did not read its context to confirm it is not a config-module `Name`.
- **F7 (launch-record letter):** No `launchedAccount` `Letter` use remains. The only `json:"letter"` is on `accountRow`, which the entry keeps.
- **F8 (stale account-form wording):** The grep for the old "default, auto or an account number" phrasings finds only the two reworded sites (`README.md:122`, `dobbyengine/config.go:181`). It was a phrase search, so wording that differs from those phrasings would not show up.

Tool calls (2, each batching several greps; I created no throwaway repository):
1. Bash batch: greps for F8 phrasings, `"claude"` literals, and `Letter` uses and the `json:"letter"` tag. My context lacked a repo-wide search for stale and duplicate sites.
2. Bash batch: greps for `LookupAccount`, `LookupWithSource` and `AccountKey` consumers, plus numeric-account fixtures in tests. My context lacked the caller and fixture sets.
