```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2/F3 fix (`e58591b5c`) and the F4 summary bullet.

**Sets left unchecked:** none for F2, F3 or F4. I did not search beyond those for other ungated calls, which belong to the held F1.

**Findings**

1. **LOW**: `internal/battencli/catchup.go:249` (`HubCatchUp` doc). "The Bolt pull, the fetches and the pushes go through the network gate ctx carries" leaves out the hand-over. Its `HandOver` seam passes `pairteardown.RunPush{Context: ctx}`, and the fix makes that context reach the hand-over's remote calls.

2. **LOW**: `_lym/landing/summary.md`, first "To check by hand" bullet. It says the `battencli` tests pin "the gate a pass carries and a cancel of its held catch-up fetch". The fix added rows for a cancelled pass's wired catch-up and hand-over, and a `fabricengine` assertion that `HandOverTips` waits at the carried gate. None of these is listed.

3. **LOW**: `internal/pairteardown/handover.go`, `Context: push.Context` in the `HandOverRequest` that `HandOver` builds. No test fails if this line is removed. The `fabricengine` row calls `HandOverTips` directly, and the `battencli` hand-over row is cancelled earlier, at `readOriginBattenStatus`. This is the same kind of dropped hand-off that left the round-1 F5 fix ineffective.

4. **LOW**: F3's set of seams. F3 named the catch-up seam, `wire`'s `gateNetworkCalls` call and the verdict fetch. The new row covers the first two. `hubRunVerdict(c.networkContext, ...)` at `internal/battencli/arm.go:325` is still covered by no test, so replacing it with `context.Background` fails nothing. The fixer-report should say so rather than record F3 as wholly closed.

**Tool calls**
- Grep for callers of `HandOver`, `OriginBattenStatus` and `RunPush{`: my context showed only some of them.
- Grep for docs and comments that mention the carried gate: the package docs and `docs/` were not in context.
- Grep for `networkContext`, `gateNetworkCalls` and `context.Background()` in `battencli`: this reran F3's search.
- Read of `catchup.go:243-250`: the `HubCatchUp` doc comment was not in context. It was a slice read, and the batching hook flagged it.

I created no throwaway repository.
