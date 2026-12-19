```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens, checking that the fix's changes agree with their sibling code, callers and docs.

**Sets left unchecked:** none.

**Findings**

1. **LOW**: the doc comments on `HasUnpushed` and `DropRemoteTracking` in `internal/gitrepo/push.go` were not updated for F5.
   - `HasUnpushed` still says "A detached HEAD, and a branch the config read in process gives no upstream, answer true with no git." `headLacksUpstreamInProcess` now returns false first when `!r.readsInProcess()`. A detached HEAD on a wrapped handle, a reftable store or a redirected environment therefore runs `rev-list`.
   - `DropRemoteTracking` still says "A ref or setting that a read in process finds absent costs no git process." In those same cases an absent tracking ref now runs `update-ref -d`.
   - The fixer added this qualifier to `_lym/landing/summary.md` and to the helper's own comment, but not to these two exported contracts.

Everything else I checked agrees:
- **F1:** no `CloneQuery.Config` user or doc mention is left, and `autoGCOffSettings` still has users.
- **F7:** the history branch still calls the same `readEndedSet` as before, so its duplicate handling is unchanged.
- **F8:** the sentence on the in-process write in `internal/gitrepo/doc.go` still holds.
- **F9 and F10:** the hook's header comment still holds.
- **F5 siblings:** the backend sentence in the package doc now matches. The empty-range early answer in `FirstParentMessages` needs no matching check as far as I can tell: unresolved names fall through to git.
- **F12:** `git` covers every caller the grep found.

**Tool calls**
1. Grep for `CloneQuery`, the gc settings and `readGitFile` across code and docs: my context lacked the doc hits.
2. Grep for hook, repair and tracking-drop mentions: the sibling docs were not in context.
3. Grep of the gitrepo read helpers and the package doc's backend lines: most of those files were not in context.
4. Grep of `HasUnpushed` and `DropRemoteTracking` callers: F12 names a set I had not seen listed in full.
5. The history branch of `landingRunsDone`, `FirstParentMessages`, the package doc's read paragraph and the hook header: those spans were not in context.
6. The package doc's write sentence, the branch diff of `landing.go` and `readEndedSet`: needed to compare duplicate-slug handling with the old code.

No throwaway repositories created.
