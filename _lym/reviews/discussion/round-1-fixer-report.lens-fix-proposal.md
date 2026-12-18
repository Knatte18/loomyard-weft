```yaml
lens: fix-proposal
outcome: reported
```

My lens was fix-proposal: challenge the proposals the fixer carried out as proposed, and name cases where a proposal is wrong or breaks something elsewhere in the record. I found one MEDIUM and three LOW problems.

1. **MEDIUM — D4, the F1 fix ("The Codex engine's Prepare adds the per-hub agent cache that `internal/lymdirs` builds to the writable roots it hands Codex…").**
   - The proposal does not say when Prepare adds the cache: only while tenting is on, or only when the cache exists. That leaves two cases open.
   - Case 1, a hub with tenting off and the cache never created: `createGoCachesAhead` returns early when tenting is not on (`internal/shuttleengine/tenter.go:655-662`). Today's roots leave a missing folder out (comment on `writable_roots` in `internal/shuttleengine/codexengine/template.yaml:7`, and `configuredWritableRoots` in `config.go:196-202`). The new addition has no such rule, so Codex is handed a root that does not exist.
   - Case 2, a hub with tenting off whose cache already exists: an untented Codex session gets write access to the cache. It can plant a `NuGet.Config` or a cargo `config.toml` there, and later tented starts follow it.
   - That contradicts the rewritten bound in two places: "Only a start that carries its hub's tent settings looks in the cache", and planting described as done by "a session" through the tent block.
   - The fix needs a condition: add the root only while tenting is on and the folder exists, or state the untented Codex write in the bound.

2. **LOW — the D4 criterion "One row replaces `CreatesTheGoCachesTheEnvNames` and pins … that two hubs differ".**
   - Each `TestForAgent` row builds one hub (`hub, bolt := boltWith(t, tt.grants)` in the row loop, `internal/tenting/tenting_test.go`).
   - So one row cannot compare two hubs unless the table's shape changes, and the criterion does not name that change.

3. **LOW — the D5 criterion, rewritten under F2.**
   - The clause "an untented session's environment carries none of them" now has no test that can hold it.
   - Both named tests, `TestForAgent` and `TestCodeRunConfinement`, build tented starts. The nearest row, `SwitchOffRunsOutsideAnInstalledTenter`, is a code run, not a session.

4. **LOW — D10, the F4 fix ("replaces the approval way forward with one naming the layer and `shuttle.tenting`").**
   - `refusedStart` also marks every refusal `shedengine.RefusalOperatorApproval` (`internal/shuttleengine/tenter.go:263`).
   - The record changes the message but not the mark, so a missing-layer halt is still filed as waiting for an approval, while its way forward is to turn tenting off.

I created no throwaway repository.

One further tool call: I read `internal/tenting/paneline.go:95-130` to see whether `Unwrap` relies on the `"$PATH"` tail the F3 fix replaces. My context held only the line numbers from grep. It does not: a fully quoted `PATH` word is still read past, so this raised no finding.
