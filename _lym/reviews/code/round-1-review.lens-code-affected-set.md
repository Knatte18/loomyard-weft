```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed behaviour, I traced what else calls, reads or describes it and checked whether that is still correct.

**Per change, the set found:**
- **`storeWorkOriginLacks` / `countCommitsOriginLacks` signatures (clone.go):** the one caller is `hubWorkOriginLacks` at clone.go:520. Covered.
- **`compactStore` / `dropExpiredArchiveTags` signatures (housekeeping.go):** the one caller is `housekeepStores` at housekeeping.go:140. Covered.
- **New config key `fabric.origin_archive_tag_retention_days`:**
  - Covered: `config.go` constant, category and doc; `template.yaml`; `reportengine/doc.go`; both pattern backgrounds.
  - `docs/overview.md` holds no fabric key list, so nothing is missing there.
- **New hub event kind `archive-tag-expiry`:**
  - `hubevents/importance.go` classifies it by actor, the same as `bolt-squash`, so its behaviour is consistent.
  - The doc comment there still lists only the board squash as such a kind (NIT).
- **Prime dobby gains a daily job:**
  - Covered: `dobbyengine/doc.go`, `beamcli/dobbyprime.go` header, `loop.go`.
  - Not covered: `docs/overview.md:307` and `:1039`, which list the prime dobby's daily jobs (finding 4).
- **Push round caps refs per git push:**
  - Covered: `gitrepo/doc.go` and `pushround.go` qualify the cap.
  - Not covered: `pattern/PATTERN-pair-remote.md:48-49` and `internal/runpusher/doc.go:68` still say one push carries every queued ref (finding 2).
- **Origin archive tags are no longer kept for good:**
  - Covered: `PATTERN-pair-remote`, `PATTERN-fabric-boundary`, `fabricengine/doc.go`, `reportengine/doc.go`, `template.yaml`.
  - Not covered: `docs/overview.md:2301` says the run's records stay reachable after the branch is gone (finding 3).
- **Destructive guard gains the token-scoped exemption:** the guard test file's header, `PATTERN-fabric-boundary` and `fabricengine/doc.go` all describe it. Covered.
- **Declared PATTERN change:** the `PATTERN.md` line for `PATTERN-pair-remote` matches the declared text word for word. Landed.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is needed: the fix commit 3774653 tightens the gitrepo assertion to exact equality and loosens nothing.
- **Stencils:** none changed.

**Findings:**

1. **LOW, consistency, `pattern/PATTERN-fabric-boundary.md:157-162`.** The new dobby bullet was inserted in the middle of the compaction bullet, so its two continuation lines now follow the origin-expiry job.
   - The stranded lines are "It then runs a full `git gc` while no other pair is live, and otherwise a geometric repack…".
   - Read in place, they say the daily origin expiry runs gc and repack, when it is the store compaction that does.
   - Evidence: the 011-pattern.diff hunk at lines 37-42 of that piece, and the file at lines 152-162.

2. **LOW, consistency, `pattern/PATTERN-pair-remote.md:48-49` and `internal/runpusher/doc.go:68`.** Both still say one git push carries every ref queued for a remote.
   - The pattern background reads "one git push per remote carries every branch queued for it".
   - The runpusher doc reads "sends every branch queued for one remote in one git push".
   - The diff caps one push at `maxRefsPerPush` (64) and splits larger queues (`gitrepo/pushround.go:41-44` and the `runPushRound` loop), so both statements are now wrong for a large queue.
   - Evidence: my grep output for those lines, and pushround.go:216-231 in 008-internal-gitrepo.diff.

3. **LOW, consistency, `docs/overview.md:2299-2301`.** The overview says the archive tag keeps "the run's committed records … reachable after the branch is gone", with no limit.
   - With the origin retention on, origin deletes those tags and each machine drops its local copies (D3, D5).
   - So that sentence no longer holds unconditionally, and it is a remaining doc that says origin keeps archive tags for good.
   - Evidence: docs/overview.md:2301.

4. **LOW, consistency, `docs/overview.md:307` and `:1039`.** The overview lists every daily job of the prime dobby: the cache trim, the board squash, the tenter watch and the logins. It does not list the new daily expiry of origin's archive tags.
   - The `dobbyengine/doc.go` and `beamcli/dobbyprime.go` headers were updated; the overview's matching lines were not.
   - Evidence: docs/overview.md:307 and :1036-1042.

5. **NIT, consistency, `internal/hubevents/importance.go:38`.** The `Important` doc comment names "A board squash attempt is also such a kind" as the only dobby attempt kind that is classified by its actor.
   - The new `KindArchiveTagExpiry` is classified the same way but is not named there.
   - Evidence: importance.go:20-38 and event.go:65-71 in 009-internal-hubevents.diff.

**Tool calls:**
1. Grep for callers of the changed signatures, readers of the event kind, docs naming `bolt_squash`, and statements of "one git push". The manifest had the definitions but not a repo-wide search.
2. Grep of `docs/overview.md`, the hubevents kind lists, the pattern push-round mentions and the guard docs, to follow the files the first grep surfaced.
3. Read of `hubevents/importance.go:20-70` and the overview's archive lines, to check whether the new kind needed a classification row. That file was outside the manifest.
4. Read of `docs/overview.md:1036-1042` and `:2294-2310`, to confirm the wording of the stale dobby and teardown paragraphs.

I created no throwaway repositories.
