```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the change set to `_lym/discussion/decision-record.md` still agrees with the sections around it. Three findings.

1. **MEDIUM**: the rewritten `PATTERN-autonomy-module` bullet, together with D3's new Bound.
   - **Summary:** the rewritten bullet says "only the autonomy module … mails it" at a level other than off, but D3's new fallback paths bring items to the orch without the module.
   - **Evidence:** D3's Bound as changed says that with the dobby down or its tick record stale, "`orchroute` resolves the post to the orch". It also says "Creel's sweep (new) moves an untaken post held past `StaleAfter` to its fallback orch strand". In both cases an item reaches the orch at `halts` or `full` and the module never mails it. D3 also keeps "a post from a beam or the prime itself … resolves to the orch as today" at any level.
   - The bullet's wording needs an exception for those paths, or it is false as written, the same defect F4 raised.

2. **MEDIUM**: the Scope "In" list and "Notes for the plan writer", against D3 and D11 as changed.
   - **Summary:** the fixes add work in packages that Scope "In" does not list.
   - **Evidence, `internal/creelengine`:** D3 now needs changes in creel, which Scope "In" does not list:
     - `isOpenQuestion` counts an autonomy module's program as a holder;
     - a taken mark;
     - a sweep that moves untaken posts;
     - a new `PostTags.Fallback`.
   - **Evidence, `internal/shuttleengine`:** D11 adds a shell guard (new) and deny rules to the answerer's shuttle spec, which is shuttle spec work Scope does not list either.
   - Scope names only `internal/autonomyengine`, the routing, `internal/stopclass`, the stencils and the role and doc files. "Notes for the plan writer" names one creel gap, the missing reply method, and none of these.

3. **MEDIUM**: D10's new hold-notice sentence, against D10's "posts nothing more" and its acceptance bullet.
   - **Summary:** D10 now sends the hold notice to the orch, which contradicts both the unchanged D10 sentence and the acceptance bullet that say nothing more is posted.
   - **Evidence:** the new text says D3 "routes it to the module, which takes a hold notice for a run it held itself as an item for information". Under D1 and D4, an item for information is mailed to the orch. The sentence D10 kept still says "For a `settle: operator` halt it holds the run the same way and posts nothing more". The D10 acceptance bullet still says "A `settle: operator` halt holds the run and posts no further line".

Tool calls: one grep of `internal` for where the `settle:` field is written, to check the `settle:` rule in D4 and D5 against the halt line's source. My context lacked it. I created no throwaway repository.
