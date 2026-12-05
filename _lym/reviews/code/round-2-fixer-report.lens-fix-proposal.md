1. LOW: `internal/gatecli/tiers.go:93` ("The tiers of sc.editedTiers follow them, each over its own share.") and the `scope.go:89` and `scope.go:485` comments use plural wording for a set that now holds tier1 alone.
2. LOW: the spec's Per card edit "or the tiers the key leaves out, tier1 aside over those packages," reads awkwardly without a comma; it follows the review's wording verbatim.

No wrong-behavior case found for the proposal: a config with no tier1 returns early, and a package holding only tier2 tests is left to the batch gate as intended.

Calls: 1 grep for "edited tier", `editedTiers` and "each higher tier" over `internal`, `contracts`, `pattern` and `cmd`.
No throwaway repositories created.
