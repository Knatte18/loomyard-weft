Task: fix-affected-set lens, rerunning the searches behind the set-premise findings (F1, F3, F6, F2).

No findings.

- F1: the new reinterpretation ID appears only in `internal/configreg/configreg.go:162`, in `internal/configreg/configreg_test.go:63`, and at its definition in `internal/gateslot/reinterpret.go`. No other registry, doc or test lists gate reinterpretation IDs, so no list was left stale.
- F3: no other site contains the misleading `gate.farm.tier_parallel.tier1.tier1` text. The only hit was the test row the fixer changed.
- F6: `internal/farmserve/doc.go:58` already says the record keeps refused builds within a bound. The other "last refused" hits are the dobby and battencli start-refusal text, which is unrelated.
- F2: the other mentions of `gate.farm.tier_parallel` are `docs/overview.md:1020` and `internal/gatecli/doc.go:477`. Both describe the per-farm lookup and make no merge claim, so they don't contradict the new replace-whole-mapping sentence. The fixer's doc.go, template and gate-farm.md edits cover the places that mention the key's override.
- F4, F5 and F7 are single sites, so there was no set to rerun.

Tool calls (1 used of 6):
1. One combined grep over the repository for the misleading key text, the reinterpretation ID, the refused-build wording, and `farm.tier_parallel` mentions in docs and doc.go. My context did not hold the repository-wide occurrence sets.

No throwaway repositories created.
