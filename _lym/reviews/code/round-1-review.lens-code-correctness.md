```yaml
lens: code-correctness
outcome: reported
```

I ran the lens by reading the code, with one grep to check the dev-mode gate on POST routes.

**Per-function list (case run, verdict):**

- `applyBoardWrite` / `setTaskStatus`: release of a removed or changed entry gives a `*staleView` refusal (409). The write section re-checks under the lock, so the race window is covered. Correct.
- `upsertFields` / `editFields`: five cases ran, all correct.
  - Create with `title=""`: skipped.
  - Edit with only the type changed: `labels` is rebuilt from the entry's areas.
  - Project cleared to `""`: `fields["project"]=""` is sent.
  - CRLF body: the digest matches, so the field is not sent.
  - Edit that changes nothing: refused.
- `parkFields`: neither field, both fields, and a non-parked project are all refused. Correct.
- `queuePlaceOf`: first, last, and before or after with an empty anchor. Correct.
- `promoteNote`: a removed entry gives `found=false`, and `PromoteTo` then returns the stale error. A task is refused. Correct.
- `boardAnswer.refuse`: unread board gives 422 with `noView`. Stale gives 409 with `stale` (or `taken` for a create). Other errors use `refusalStatus`. Correct.
- `serveBoardWrite`: unknown op gives 404. Oversize body gives 422. The dev-mode POST gate at `server.go:186` gives 403 before the route, which matches the docs. `request.Query.Del` and `Set` work on the cloned query. Correct.
- `runBoardWrite`: a closing server's `life.begin` error is not an `unreadBoard`, so it maps to `refusalStatus` (409 per the test). The `end` deferral is correct.
- `boardProjects` / `section`: a folded project with a form open falls back to `Loose`. An entry with empty `Project` would drop out of every project, but the view always sets a project handle. Correct.
- `serveBoardFile`: only files the view lists are read, and the path is single-segment. Correct.
- `costWindow` / `drawDays`: day zero opens at today minus `days-1`, in UTC. A day with only unknown-cost sessions draws no segments and `TotalY=108`. The stacked sum never exceeds the scale. Correct.
- `fillLandedPage`: the median is taken over the whole window before the filters. A zero median with a positive figure marks the run hot, which is intended. Day filter in UTC. Correct.
- `formatRunCost`: all sessions unknown gives a dash, partial gives `$x+`. Correct.
- `tokenParts`: rounding from the running share, so the parts sum to the length. A zero total gives zero widths. Correct.
- `costCache`: the entry lock is held during the read, and `TryLock` stops pruning a read in flight. Correct for the documented staleness. The live list is not part of the key, so up to two minutes of stale live runs, which the docs state.
- `reportengine.ComputeCost` days, runs and live: `addRun` runs before the landed and cancelled branches, so cancelled runs count in the by-day aggregate. Session ids are de-duplicated. A live run with no branch gives empty usage and `Rows=[]`. Tagged live slugs are left out of `Live`. Correct.
- `readAsking` `live`: any state other than dead or unknown counts as live. Correct.
- `WriteLauncher` and `serveAuth` with a layout: the layout is query-escaped and goes into the next URL. Correct (not traced further into `layoutPageURL`).
- `viewcli.Open`: sets `deps.Layout`. The run-agent refusal sits in the callers. Correct.
- `hubboard.Config`: `ApplySkipEnv` is applied here and again in `boardcli`. It is idempotent, so no defect.
- `view.js` `htmx:configRequest`: the board write URL already carries the panel's query, and the page query is appended again, so params are duplicated. The server reads the first value and `Query.Del` clears all, so no wrong result.

No finding came out of this lens.

**Tool calls:**
1. `grep` over `internal/hubview/*.go` for `StatusForbidden` and `s.dev != nil`. My context lacked the dev-mode POST gate, and `server.go:186` has it.

No throwaway repositories created.
