```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes, ran one concrete case through each, and report what came out wrong.

**List (function or branch — case run — result)**
- `offerDrafts`, `Deps.Board` nil — returns nil — correct.
- `offerDrafts`, `Board()` or `ListTasksFull` fails — the error comes back and the step retries next tick — correct.
- `offerDrafts`, `readRecord` fails — returns before any offer, so nothing is mailed without being recorded — correct.
- `offerDrafts`, a unit whose fingerprint matches the record — it is not mailed and stays in `standing` — correct.
- `offerDrafts`, a unit whose fingerprint differs and whose `offer` fails (no orch, a forward-file write error, `PostTagged` error) — it stays out of `standing`, so the next tick retries — correct.
- `offerDrafts`, a unit that stops qualifying for a reason other than an entry change (level read fails, level drops below full, a project member stops qualifying, a project park) — its slug is pruned and it is offered again once it qualifies, with no entry change — **wrong against the stated contract** (F1).
- `offerDrafts`, `updateRecord` fails after the offers were mailed — the error is returned, the record keeps its old map, and every new offer is mailed again each tick while the write fails — **wrong** (F4).
- `offerDrafts`, record `Offered` nil and `standing` empty — `maps.Equal` reads true, so nothing is written — correct.
- `offerDrafts`, error join — a nil `updateRecord` result appended to `failures` is ignored by `errors.Join` — correct.
- `offer`, no orch recorded — wraps `dobbyengine.ErrNoOrchStrand`; `noteStep` logs once per episode — correct.
- `offer` → `dispatch`, a single-task unit at full — `rowOf` gives `release-draft`, the verdict is orch, the frame is orch with the draft-offer rules, the post is tagged run=slug and a hub event is recorded — correct.
- `offer` → `dispatch`, a project unit whose members qualify but whose project slug resolves to another level — **wrong verdict** (F2).
- `offer` → `dispatch`, level drops between the plan and the dispatch, or reads unread — operator frame wrapping the draft-offer rules; the slug is recorded as offered, then pruned on the next tick at the lower level — acceptable as a fallback.
- `offer` → `dispatch`, `holdHeldRound` — `KindDraftOffer` is not among its kinds, so no hold — correct.
- `offer`, delivery to an orch strand that is gone or replaced — the post succeeds and the slug is recorded, but the mail stays under the old strand's name — **gap** (F3).
- `offerFingerprint`, a single task — marshals `[task]`; map keys come out sorted, so the result is deterministic — correct.
- `offerFingerprint`, a project — marshals the project plus its members — correct.
- `offerFingerprint`, a park on an ancestor project, or a change to the wait set — not in the digest — matters only through F1's pruning.
- `offerFingerprint`, any write to the entry (`Revised`, `Released`, `Handle`, `AheadOf`, `Priority`, `Order`) — changes the digest — correct by design.
- `offerLine`, a task with empty `DependsOn` and no `Waits` — only the head part — correct.
- `offerLine`, a project with two members — head names both, then one part per member — correct.
- `planOffers`, `releasedAhead` removed — the simulated `waitsOn` edges still exclude cycles across units — correct for cycle safety.
- `rowOf` / `instructionOf`, `KindDraftOffer` at off, halts, full and unread — operator, operator, orch, operator — correct.
- `Tick` order — `offerDrafts` runs under `m.mu` and is the only writer of `Offered` — correct.

**Findings**

1. **MEDIUM — design — `internal/autonomyengine/release.go` (`offerDrafts`, the `standing` rebuild).**
   A draft that drops out of the plan for a reason other than an entry change loses its record entry, so the orch gets it again although no entry changed.
   Such reasons are a failed level read, a level drop and return, a park on an ancestor project, or one sibling member's level.
   A transient level-read failure (`Decide` with read false answers the unread column, off, so the draft no longer qualifies) re-mails every standing draft offer on the next good tick.
   That breaks "a draft the orch leaves is not offered again until the entry changes".
   Evidence: `release.go:186-189`, which offers only on `VerdictOrch`; `release.go:192-207`, where only units planned this tick enter `standing` and `record.Offered = standing` replaces the map; `dobbyautonomy.go:67-73`, where the level read can fail per slug.

2. **MEDIUM — design — `internal/autonomyengine/release.go` (`offer`) with `module.go:136-140` (`dispatch`).**
   A project unit qualifies on each member's level, but `dispatch` reads the level of `item.Slug`, which is the project's slug.
   A member that sets `beam.autonomy: full` in its own `run_settings` under a project whose chain resolves halts makes the unit qualify.
   The forward then carries the operator frame, "Relay this item to the operator", over the release rules.
   The slug is recorded as offered, so the orch never gets the orch-frame offer until an entry changes.
   Evidence: `release.go:58-60` and `release.go:86-90`, where qualification is per member; `release.go:192`, where the item `Slug` is `unit.Slug`; `module.go:137`, `Level(item.Slug)`; `dobbyautonomy.go:72`, where the level is read per slug through the task setting chain.

3. **LOW — design — `internal/autonomyengine/release.go` (`offer`, recorded on `PostTagged` success).**
   An offer counts as delivered once creel accepts the post.
   When the orch that `Orch()` resolved (the nearest live orch up the beam chain) goes away, creel keeps the unread offer under that orch's name.
   The fingerprint is recorded and the entry did not change, so the offer is never mailed to the orch that now resolves.
   The draft waits silently until the old orch strand returns or the entry changes.
   Evidence: `internal/creelengine/doc.go:297`, "Unread program mail waiting for a hub orch's strand ... stays under the orch's name"; `dobbyautonomy.go:58-65`, where `Orch` resolves through `orchroute.From` with `OrchLive`; `release.go:197-204`.

4. **LOW — design — `internal/autonomyengine/release.go:205-207` (record write after the offers).**
   The offers are mailed before the record is written.
   If `updateRecord` fails, each later tick finds the old fingerprints, mails every new offer again, and fails the write again.
   The orch gets one duplicate per tick for as long as the write keeps failing.
   The error is logged only once per episode through `noteStep`.
   Evidence: `release.go:192-207`; `relay.go:83-92`.

Tool calls:
1. Read the `boardengine.Task` struct, to see what the fingerprint marshals; the manifest lacked it.
2. Grepped creel's `doc.go` for give-up and unanswered handling, to see how creel treats a post to a gone orch; the manifest lacked it.
3. Read `internal/creelengine/doc.go:290-330` on removed holders and the fallback sweep, for the same reason.
4. Read `boardengine.NewParks` and `Parks.Of`, plus the rest of `Task`, to see whether a park lives on the entry or an ancestor; the manifest lacked both.

I created no throwaway repositories.
