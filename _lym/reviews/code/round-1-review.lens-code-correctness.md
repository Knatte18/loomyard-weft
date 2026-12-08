```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

## Cases run

- **`offerDrafts`, `Board` nil:** returns nil before any read. Correct.
- **`offerDrafts`, first sight of a new draft (no `Offered`, no `Pending`):** `pending = {f, now}`, `now.Sub(Since)=0 < window`, so the draft is not due. The record is written with the pending entry. Correct.
- **`offerDrafts`, same fingerprint on a later tick, ≥ window:** keeps `Since`, so the draft is due. It is mailed, moved from `waiting` to `standing` and removed from `Pending`. Correct.
- **`offerDrafts`, write inside the window (fingerprint f1→f2):** `pending.Fingerprint != f2` restarts `Since=now`. Correct.
- **`offerDrafts`, offered at f1, changed to f2 (pending), back to f1 inside the window:** `Offered==f1` puts it in `standing`. The pending entry is not copied into `waiting` and the slug is in `planned`, so the trailing loop does not keep it, and it is dropped. No re-offer. Correct.
- **`offerDrafts`, `offer` returns an error (no orch, board reopen fails, send fails):** `mailed` is nil, the due units stay in `waiting` with their old `Since` and are persisted, and the next tick retries with no new wait. Correct.
- **`offerDrafts`, `offer` returns `nil, nil` (every unit left out):** the units stay in `waiting`. Next tick a released lone task is no draft, so it leaves the plan and is dropped. A project with a released member re-plans with a new fingerprint and gets a fresh `Since`. Correct.
- **`offerDrafts`, unit not planned this tick (failed level read):** `planned[slug]` is false and `namesDraft` is true, so the old pending entry is kept unchanged. If it returns unchanged it is due at once, as the doc states. If it changed while unplanned, `Since` restarts. Correct as documented, but see finding 2.
- **`offerDrafts`, `offerFingerprint` error:** `planned[slug]` was already set, so the trailing loop does not keep the old pending entry and the wait restarts. `json.Marshal` of `Task` cannot realistically fail, so this is unreachable. No finding.
- **`offerDrafts`, record `Pending` nil and `waiting` empty:** `maps.EqualFunc` finds them equal (both length 0), so there is no write. Correct.
- **`offerDrafts`, `Since` JSON round trip:** compared with `Equal` (instant), and `Sub` uses the wall clock after decode. Correct.
- **`offerDrafts`, `updateRecord` failure after a successful mail:** `Offered` is not recorded, the old pending entry (already due) stays, and the next tick re-mails. Same as at base. No new finding.
- **`offer`, one kept unit:** `item.Slug` is set, so the line reads `[autonomy] draft-offer <slug>:` and the run tag is the slug. Correct.
- **`offer`, two kept units:** `Slug` is "", so the line reads `[autonomy] draft-offer: path`. The frame's `{{if .slug}}` renders nothing and the file name is `draft-offer-<hash>.md`. Correct. The run tag and hub event are empty: see findings 1 and 3.
- **`offer`, fixed `VerdictOrch` against `dispatch`:**
  - `holdHeldRound` returns false for kind `draft-offer`.
  - `closingStencilOf` returns "" for it.
  - The row is `ActionReleaseDraft`, which the plan's `offered` already required to be orch for every task and for the project.

  It matches `dispatch` except when the level changes between the plan and the mail inside one tick. That window is negligible. Correct.
- **`send`, non-question with empty run tag:** `storePost` accepts an empty `Run` (`verbs.go:252`), and `DropRun` simply never matches it. No error. Correct.
- **`Tick`:** passes `now` to `offerDrafts(now)`. Correct.

## Findings

1. **LOW, `design`: `internal/autonomyengine/module.go:150` (`send` doc) with `release.go:310-313`.** A batched offer carries no run tag and no slug, which contradicts `send`'s doc ("Every forward carries the item's run, or its slug when the item's tags name none"). At base the draft slug was the run tag, so once a released draft ran and was torn down, `DropRun` dropped its unread offer. A multi-draft offer can now never be dropped that way.
   - Evidence: `module.go:157-160`, `creelengine/verbs.go:1447-1458`.
2. **LOW, `design`: `internal/autonomyengine/release.go:258-262`.** An unplanned draft's pending entry is kept with its old `Since` even while the draft is unplanned because it is parked. Unparking is a board write. If the unpark restores the fingerprint the pending entry holds, the draft is due on the very next tick with no quiet window. That contradicts "a write within the window starts it again" (`release.go:184`).
   - Evidence: the fingerprint covers park per `release.go:323`, and `planOffers` drops parked drafts at `release.go:72-74`.
3. **LOW, `design`: `internal/autonomyengine/release.go:310-316` via `module.go:174`.** The hub event for a batched offer is recorded with `Entry{Slug:""}`, and its `what` names none of the drafts offered. The event record therefore loses which drafts were offered; at base each offer's event named its slug.
   - Evidence: `module.go:174-175`, `hubevents/event.go:135-138`.

Tool calls: none made. The inherited context held every definition needed.
Throwaway repositories created: none.
