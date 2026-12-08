```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the diff through the code-affected-set lens: what its changes force outside the lines it touches.

**Per change, the set found:**

1. **Forward line of a draft offer loses its slug when it offers several drafts** (`forwardLine` via `send`, empty `Item.Slug`).
   - `docs/overview.md:2344`: updated, covered.
   - `contracts/orchrole/orch-role.md:67`: gives the line as `[autonomy] <kind> <slug>: <path>`. Lines without a slug already existed for report and intake, so this is only a NIT.
   - `module_quiet_test.go:54`: still matches on the prefix `"[autonomy] draft-offer "` with a trailing space, so a batched offer reading `draft-offer:` would slip past it. That test plans only one unit at a time; the code-tests lens owns it.
   - `release_test.go`: covered.
   - No Go code parses the line (grep found none).
2. **Creel `Run` tag empty for a batched offer.**
   - `creelengine` `storePost` accepts an empty `Run`.
   - `DropRun` refuses an empty run, and only a run's slug drops mail, so a batched offer is never dropped. Draft slugs are not runs, so no teardown relied on that before. Covered in effect.
   - The `send` doc comment is left wrong; see finding 2.
3. **Hub event with an empty slug** (`m.record(item.Slug…)` in `send`).
   - `hubevents.Entry` allows empty fields ("an event about no entry"), and `digestfile` keys on `""`.
   - The batch's mail event no longer names the drafts it offered; see finding 3.
4. **Relay record key `pending_offers`.**
   - Only `autonomyengine` reads or writes it, through `internal/state`, so `PATTERN-tolerant-records` holds. Covered.
5. **`offer`/`offerDrafts` signatures (ctx dropped, `now` added).**
   - The one caller, `mailbox.go` `Tick`, is updated. Covered.
6. **`dispatch` split into `send`.**
   - Callers of `dispatch` (`Hand`, `mailInformation`) are unchanged in behaviour. Covered.
7. **Kind stencil's batched wording.**
   - Changed in `autonomy-kind-draft-offer.md`.
   - The rule ordering drafts that share a module label is left narrower than batching needs; see finding 1.
   - Its Go doc at `contracts/stencils/stencils.go:1094` and `KindDraftOffer`'s doc at `item.go:35` stay singular; see finding 4.
8. **Quiet window behaviour.**
   - `doc.go`, `mailbox.go`'s `Tick` doc and `docs/overview.md` are updated.
   - `role-triage.md:33,46` and `autonomy-kind-triage.md:9` ("comes back to you as the module's draft offer") still hold under a delayed offer. Covered.
9. **PATTERN entries.**
   - `PATTERN-autonomy-module` holds: the plan still asks the release-draft row for each unit.
   - The directive declares no PATTERN changes.
10. **Commit message.**
    - The `Root-Cause:` trailer names the defect the diff removes (mailing an offer as soon as the fingerprint differed).
    - There is no `Pattern-Departure:` trailer, and none is needed. Covered.

**Findings:**

1. **MEDIUM** · consistency · `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:17-19`
   - The stencil's ordering step tells the orch to add "each still open draft you released from another offer that shares a module label with it", plus project members.
   - When one offer was one draft, "another offer" reached every other draft. Now two drafts listed in the same batched offer that share a module label fall under neither clause, yet line 17 says such drafts "need an order from you".
   - Batching narrowed a rule the board entry did not ask to change (rubric, Stencil wording).
   - Evidence: stencil lines 4 and 17-19; `release.go:310` joins several units into one item.
2. **LOW** · consistency · `internal/autonomyengine/module.go:150`
   - `send`'s doc says "Every forward carries the item's run, or its slug when the item's tags name none". A batched draft offer carries neither: `item.Slug` is empty and its tags are zero.
   - `dispatch`'s doc at `module.go:131` still gives the reason, "so a run's teardown can drop it".
   - Evidence: `release.go:310-313`; `module.go:157-160`.
3. **LOW** · consistency · `internal/autonomyengine/module.go:174`, reached from `release.go:316`
   - The hub event for a batched offer is recorded under slug `""` and reads "mailed … the draft-offer item", so the event record no longer names which drafts were offered.
   - Before, there was one event per offered slug. The drop events (`release.go:300`) still name their slug, so the record is now asymmetric.
   - Evidence: `module.go:174-175`; `hubevents/event.go:135-138`.
4. **NIT** · consistency · `contracts/stencils/stencils.go:1094` and `internal/autonomyengine/item.go:35`
   - Both docs still describe "the module's offer of a releasable draft task", singular, while an offer now lists one line per draft.
   - Evidence: `stencils.go:1094`; `item.go:35`; stencil line 1.
5. **NIT** · consistency · `contracts/orchrole/orch-role.md:67`
   - The orch role gives the module's line as `[autonomy] <kind> <slug>: <path>`; a batched draft offer now has no slug.
   - Report and intake lines already lacked one, so the gap predates this diff, and the diff widens it.
   - Evidence: `module.go:198-203`.

**Tool calls:**
- Grepped docs and contracts for draft-offer wording, and read `stencils.go:1092-1098`: to find doc and stencil readers of the offer beyond the manifest.
- Grepped for `[autonomy]` line-format readers: the orch role's description of the line was not in the manifest.
- Read `orch-role.md:62-74`: to read that line-format description in full.

I created no throwaway repositories.
