```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch with a concrete case and checked it against the base code in the diff. **No correctness findings.** This was static tracing only; I ran no tests.

**Runner and shared pieces**
- `keepingLastError`, failed action: that runner's error is returned and cleared by a later success. Correct.
- `refuseUnsuppliedSeams` in `PushPairAnchored` and `coalescePushSides`, zero and non-zero `Here`: correct.

**Merge, merge-in, merge-in-at**
- Pre-lock order (record, foreign, dirt, guards, up-to-date), with a record present, foreign state or a corrupt record: correct. `mergeRecordExists` already loaded the record at base.
- Under-lock re-reads (record, foreign, dirt, starts) with state appearing during the lock wait: correct.
- Told SHA that does not resolve, and `warpSHA` empty: correct.
- Sync step: no upstream, equal, behind, ahead, diverged, failed fetch, failed fast-forward: correct, wrapping included.
- Merge start: record write fails; start fails; start fails then reset fails (record kept, reset error returned); delete fails: correct.
- Conflicted attempt, merge-in and merge: correct.
- Conclude: adopted, committed, commit fails, record save fails, fast-forward, up to date: correct, mutation order included.
- `MergeVerdict` and `recordOutcome` result fields: correct.

**Merge lifecycle**
- Continue: no record, foreign state, standing conflict with and without a list, incomplete attempt, lost merge, adoption, recorded commit: correct.
- Abort: each side landed, code-side head read fails, reset fails: correct.
- Stage resolved: empty paths, stray path, no record, code-side stage fails: correct.
- Stage tracked: no record, foreign state: correct.
- `JudgeMidMerge`, `RecordsMidMerge`, `MergeBlocked`: correct.
- `PickMergeSource`, `JudgeSync`, `ConcludeMayHaveLanded`, `JudgeRecordedMergeGone`, `JudgeConcludeAdoption`, their engine ask loops, `UnifyConflictPaths`: correct.

**Takeover**
- `ReadUpstreamTakeover` and decoder: no upstream, no record, no entry, unparseable bytes, unsupplied seam: correct.
- `JudgeTakeover`, `takeoverStop`, `primeTakeovers`: correct.
- `TakeoverSlugs` with empty and repeated trailers: correct. `unpushedTransitionSlugs` has only the one caller.
- `TakeOverRun`: second teardown lock held (first released), fetch fails, each archive fails, drop-local fails, first landing fails, mark drop: correct.
- Landing: no status record; commit fails; push fails without rejection; rejection with delays left, exhausted or empty; retry read fails; replay conflicts; replayed tip with no record; entry drop fails: correct, joined errors included.

**Hand-over**
- Owed tip: no upstream, no tip, tip not held, origin absent, holding, lagging or diverged; lost lease; create fails; given-up tip deleted or moved back, and each of those failing: correct.
- The owed-tip step now takes `req.Slug` where base took `pair.WorktreeName`. These are equal for the production caller I read, so I do not file it.
- Pair archive partly failing, parent reads and reset, prime-only request, notice tags, mark last: correct. The runner re-copies the facts after every action list, so the notice sees the tags.

**Discard, task patch, integrate, origin reads**
- `DiscardRule`: no local tip, tag fails, delete fails: correct.
- `DiscardOriginRule`: no origin remote, neither tip, each containment case, diverged, compare fails, push fails, origin delete fails (tags kept): correct. The origin delete is leased, so a done action does mean the branch was deleted.
- `JudgeMergeInOnly` with an empty log and with `since` at HEAD, `SkippedPath`, `JudgeIntegrateChange`, `IntegrateSkipsCommit`, conflict text: correct.
- `OriginParentRunStatus`, `OriginBattenStatus` and their `adoptcli`, `pairteardown` and `loomcli` callers, not found and parse error: correct.

**Outside this lens:** no production path appears to construct `*ErrUnmergeableState` any more, though `mergeresolve` still matches it. I did not search exhaustively; the affected-set owner should check.

**Tool calls**
1. One shell call reading `mergeRecordExists`, `deleteRemoteBranch` and the callers of `unpushedTransitionSlugs`. My context lacked their bodies and the caller list.
