```yaml
lens: fix-affected-set
outcome: reported
```

Task: reran each set-premised finding's search to check the fix covers every member.

**Unchecked:** none of the set-premised findings (F1, F3, F4, F7). F2's caller set was not searched again; the parent's `go vet` of the changed packages passing covers removed-symbol callers there. F5 and F6 are single coverage gaps, not sets.

**Findings**

1. **MEDIUM** — F1; `_lym/landing/summary.md` "A runner takes its inputs from its action's fields", and the rewritten `runEnv.anchor` / `doc.go` text.
   - Only the look errors and the wire anchor and names moved onto actions. Other anchor-only runners still take verb inputs from `env.anchor`.
   - `runAnchorUnwire` ignores its action (`_`) and reads `c.from`, `c.names`, `c.pair` (`anchorchange.go:550-562`), although the core emits `Action{Kind: ActionAnchorUnwire, Path: facts.From}` (`fabriccore/anchorchange.go:201`).
   - `runWeftContentMove` reads `c.weftPath`, `c.from`, `c.to`, `c.names` (`:567-570`).
   - `runMoveRecordWrite` reads `c.from`, `c.to`, `c.kind` (`:575-577`).
   - `runWeftIntegrate` reads `c.weftPath`, `c.to`, `c.names`, `c.from` (`:582-587`).
   - `runMovePathsRestore` reads `c.weftPath` and `c.movePathspecs()` (`destroy.go:3206-3208`).
   - F1's fix says "Move each verb-specific input off runEnv onto the action". The summary's sentence states a behaviour the code does not hold. Either move these inputs or narrow the claim and report F1 as partly done.

2. **LOW** — F7; `summary.md` note "Some exported reads that rule runs reach still build their own reader, such as `List`".
   - `pushanchored.go:306` still calls `recordsCeilingAt(newSnapshotReader(l.HubPath, nil), ...)` inside the `pushSide` closure. The records-landing rule run reaches that closure through `env.pushSide` (`:370-372`).
   - It is an unexported helper, so it is neither fixed nor covered by the note about exported reads.

3. **LOW** — F7; the same note and the `replay.go` reader threading.
   - `withoutFinalizeEntered` (`replay.go:283-297`) builds its own `newSnapshotReader(l.HubPath, nil)`. It is an unexported helper, called from `originreconcilemoves.go:586`.
   - I did not verify whether a rule run reaches that caller, or whether `readFinalizePair` / `readFinalizePrime` open further readers. If a run does reach it, the note does not cover it.

**Sets that check out**
- F1's named members: no `env.push` remains. The `retryPush` and `pushSide` seams are fed by action fields, and `runLymDirMove` reads `LookErr`.
- F3: the only `gitrepo.New` reference left in engine non-test code is `snapshotread.go:105` (plus the `doc.go` mention).
- F4: all four `FetchUnderHeldRemoteRefs` call sites (`recordsprobe.go:201`, `originreconcile.go:229`, `remoteleftover.go:156` and `:191`) have allowlist entries. The `:156` argument list holds `--refmap=`, matching its reason.
- F7's named members: `PathTracked` has no engine caller left, and `pullPairSide`'s `Open` is gone. `CommitRecordsPaths`, `ExcludeAnchoredDir`, `HoldRecordsWriteLock` and `CommitShortname` showed no runner caller in the search. Both ownership kinds that now read `own.repo` get it from their constructors.

**Tool calls** (6; no throwaway repositories created)
1. `cat` of the review file: its verbatim findings and fix keys were only summarized in my context.
2. grep for `env.anchor`/`c.facts`/seams, `gitrepo.New` and unlocked fetches: I needed the F1, F3 and F4 searches rerun over the current tree.
3. grep for reader and `Open` sites, plus file line counts: the F7 search rerun.
4. spans of `anchorchange.go`, `destroy.go`, `remoteleftover.go` and the ownership constructors: the anchor runner bodies and fetch arguments were not in context.
5. grep for callers of the reader-building helpers: reachability for F7.
6. spans of `pushanchored.go`, `replay.go`, `reconcile.go` and the core anchor actions, plus a caller grep: needed to confirm findings 1–3.
