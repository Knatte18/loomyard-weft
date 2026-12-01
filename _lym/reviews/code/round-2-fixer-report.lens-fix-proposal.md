Task: challenge the F2 proposal (drop the engine `DeriveWarpName` delegate, call `fabriccore.DeriveWarpName`).

No findings.

Evidence: commit 18c2d61de touches 5 files, all in `internal/fabricengine`. A search of the repository outside `internal/fabricengine` and `internal/fabriccore` finds no `DeriveWarpName` caller, including docs and `cmd/`. Each remaining use is the `fabriccore.` form. The change only swaps which package the call goes through, so behaviour is unchanged. The exported engine symbol is gone and nothing outside the package referenced it.

Tool calls:
1. `git show 18c2d61de --stat` plus a repo-wide grep for `DeriveWarpName`. I needed this to confirm the commit's file set and that nothing outside the two packages still uses the removed symbol. My context held the edits but not that repo-wide search.

Throwaway repositories created: none.
