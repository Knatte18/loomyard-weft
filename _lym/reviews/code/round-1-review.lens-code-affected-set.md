```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I listed what the diff's changes force outside their own lines and checked each member.

**Per change, the set found and whether it is covered**

1. **The tracking-ref write moves in process** (`moveTrackingRef` → `updateTrackingRefInProcess`, plus its reflog entry).
   - Reflog readers rely on the `&lt;old&gt; &lt;new&gt; &lt;identity&gt; &lt;unix&gt; &lt;tz&gt;\t&lt;subject&gt;\n` shape and the `update by push` subject. They are `parseReflog` (`internal/gitrepo/refscan_inprocess.go:286`), `fabriccore.TrackingValues` (`internal/fabriccore/rewrite_test.go:197`), `internal/fabricengine/broadreconcile_test.go:285` and `internal/hubforge/template_test.go:227`. The format string at `trackingwrites.go` (diff line 435) matches that shape. Covered.
   - Other callers are `ownbranch.go:253` (`UpdateRemoteBranchLeasedUnderHeldLocks`) and `push.go:283` (the delete path, which still runs git). Both are consistent with the changed doc comment. Covered.
   - The remote-refs lock rule and its scan, `internal/fabricengine/remoterefslock_test.go`, cover fetch argv only, and the write still runs under `withRemoteRefs`. Not affected.
   - `PATTERN-lym-files`' tracked-file locks (`pattern/PATTERN-lym-files.md:229-239`) govern locks beside files in `_lym` or a Bolt checkout. A `.lock` in the git dir is git's own protocol and not a tracked file, so there is no violation.
   - `PATTERN-sole-parsers` lists no git on-disk format such as packed-refs, loose refs or config, so the new text parsing breaks no sole-parser entry.
   - The census doc `docs/research/git-call-census.md` keeps line 129 (table) and line 266 ("none" proposal) as the measurement record. Its preamble and the `docs/research/README.md` index entry are updated, so `PATTERN-research-preamble` is satisfied. Covered.

2. **`SetBranchUpstream` gains an in-process path, and `recordPush` delegates to it.**
   - The callers are `internal/fabricengine/destroy.go:1929` (seed of the records store) and `pushdestination.go:128`. The seed's way-forward message is still true. Covered.
   - The `refwrites.go:1` file header ("set a branch's upstream") still holds. Covered.

3. **The pinned list in `cmd/lym/gitrepoboundary_test.go` drops `recordPush`.**
   - `recordPush`'s body no longer calls a runner: it calls `moveTrackingRef` and `SetBranchUpstream`, both still pinned. The two new in-process functions call no runner, so they rightly stay unpinned. Covered.

4. **The PATTERN index line and background change.**
   - The index line in `PATTERN.md:34` is updated. The directive renders no separate declared-changes list, so "Declared PATTERN changes landed" raises nothing.
   - The background's opening summary (`pattern/PATTERN-gitrepo-client-boundary.md:3`) is not updated. Finding 2.
   - The "Each such method is pinned" sentence (line 35) is now misplaced. Finding 1.

5. **The `internal/gitrepo/doc.go` package doc and the file headers of `pushdestination.go` and `trackingwrites.go`** match the code. Covered.

6. **Commit messages** (`ed60ca784`, `31fc07e02`) carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: no assertion is loosened, and the task is not a bug fix. Covered.

**Findings**

1. **LOW, consistency**, `pattern/PATTERN-gitrepo-client-boundary.md:25-35`.
   - The new bullets on in-process git-dir writes sit directly above "Each such method is pinned in `cmd/lym/gitrepoboundary_test.go`, like every other CLI-bound method."
   - That sentence now reads as if it covers the in-process writers, but those call no runner and are not in the pinned list (`cmd/lym/gitrepoboundary_test.go:26-155`).
   - Its referent was the git-running reads of the bullets above it. The fix is to move the sentence back under the read bullets, or name its referent.

2. **NIT, consistency**, `pattern/PATTERN-gitrepo-client-boundary.md:3`.
   - The background's opening summary still lists only fetch/pull/push under the remote-refs lock.
   - It omits the clause the index line gained at `PATTERN.md:34`: "a git-dir write in process only where git writes the same bytes, under git's lock file".
   - The summary and the index entry now disagree on the rule's scope.

No throwaway repositories were created.

**Tool calls**
1. grep of `pattern/PATTERN-sole-parsers.md` and `pattern/PATTERN-lym-files.md` for lock and git-format rules: neither background was in context.
2. Read of `pattern/PATTERN-lym-files.md:200-259` (the tracked-file locks section): needed to judge the `.lock` files against that rule.
3. Repo-wide grep for `update by push`, `config.lock` and the old doc wording: to find readers and docs of the changed write outside the diff.
4. grep for guard tests and census expectations (`update-ref`, `config branch.*`, `SetBranchUpstream` callers): the callers outside `gitrepo` were not in context.
5. grep for tests naming `PATTERN-gitrepo-client-boundary`, then of `internal/fabricengine/remoterefslock_test.go`: to see whether a scan enforces where tracking refs are written.
6. Read of `internal/gitrepo/refwrites.go:1-15`: its file header was not in context.
