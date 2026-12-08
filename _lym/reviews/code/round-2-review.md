---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/autonomyengine/release.go:242
    summary: "The arbiter's ruling arbiter-r1-a929b2 (option b) is not carried out: offerDrafts still makes each offer due on its own wait, so drafts written minutes apart go out as separate offers, and no cap exists"
    fix: "In offerDrafts in internal/autonomyengine/release.go, stop deciding due inside the plan loop (the `if now.Sub(pending.Since) >= offerQuietWindow { due = append(due, unit) }` at line 242). Collect each planned, not-yet-offered unit with its pending entry instead. After the loop, take the latest Since among those entries. When now.Sub(latest) >= offerQuietWindow, every collected unit is due. Otherwise, when any collected entry has now.Sub(Since) >= the cap, due is every collected unit whose own now.Sub(Since) >= offerQuietWindow. Add the cap as a named constant beside offerQuietWindow, `offerWaitCap = 3 * offerQuietWindow`, with a doc saying it stops a draft edited without end from holding back the rest, and expose it in export_test.go as OfferWaitCap the way OfferQuietWindow is exposed. Rewrite the offerDrafts doc lines 183-187 to say that every waiting offer falls due together once no waiting offer has changed for offerQuietWindow, and that once one offer has waited offerWaitCap, every waiting offer whose own wait has reached the window goes out. Make the same change to the wait sentences of internal/autonomyengine/doc.go (lines 61-63 of the package doc), docs/overview.md (the paragraph opening \"A draft is offered only once its entries have stood unchanged\"), the Tick doc in internal/autonomyengine/mailbox.go (\"Each waits until it has stood unchanged for a quiet window, and all those due at now go in one offer\") and the Quiet window bullet of _lym/landing/summary.md. In TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull in internal/autonomyengine/release_test.go, the first offer changes: draft, rewritten at start+4m, now holds blocked and lone back until start+4m+window, so the first offer lists draft, blocked and lone together; update the step's comment and want to match. Add a staggered-drafts step (two drafts written a few minutes apart arrive in one offer once the later has stood the window) and a cap step (a draft rewritten every few minutes for more than offerWaitCap does not hold back another draft that has stood the window, which goes out alone at the cap) to that test, as the ruling asks. Prove it with `lym gate test --tier 1 ./internal/autonomyengine`. Unverified: that the test fails when the latest-Since rule or the cap is removed."
prior:
  - id: F1
    status: resolved
    answer: The stencil now reads "add each still open draft you released, from this offer or another, that shares a module label with it", so two drafts of one batched offer sharing a module label are ordered.
  - id: F2
    status: resolved
    answer: tickAt(now.Add(window)) follows the level flap, at 10:39 against a flap at 10:28-10:29, so a fresh wait for lone would fall due and show as an extra offer against want.
  - id: F3
    status: resolved
    answer: The guard's prefix is "[autonomy] draft-offer", which matches both "[autonomy] draft-offer lone:" and "[autonomy] draft-offer:".
  - id: F4
    status: open
    answer: Ruled in scope by the arbiter as option (b); the code still makes each offer due on its own wait and has no cap. Carried as F1, class design.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: offer records one event per kept unit when it mails several; a one-unit offer keeps send's event under the unit's slug.
  - id: F7
    status: resolved
    answer: The fixer's variant is accepted. underPark checks every draft task the slug names, itself or a project member, through parks.Of, which also covers a member parked alone, which the proposed fix missed.
  - id: F8
    status: resolved
---

### [MEDIUM] The ruled batch widening and wait cap are missing

**Location:** `internal/autonomyengine/release.go:242`

**Issue:** The record's ruling `arbiter-r1-a929b2` chose option (b) for round 1's F4.
It says every waiting offer falls due together once no waiting offer has changed for `offerQuietWindow`,
and a cap of three windows on an offer's own wait stops a draft edited without end from starving the rest.
It also asks for doc updates, a staggered-drafts case and a cap case in `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`.
None of the commits since round 1 touch this.
`offerDrafts` still adds a unit to `due` as soon as its own `now.Sub(pending.Since)` reaches the window.
There is no cap constant, and the test still expects `{blocked, lone}` and `{draft}` as separate offers four minutes apart:
exactly the split the ruling removes.
The parent ruled this finding in scope, so it is carried as `design` rather than `decision`.

## Focus verdicts

- `release_test.go`, level flap of lone: after `delete(levels, "lone")` the test ticks at `now.Add(time.Minute)` and then at `now.Add(window)`.
  Tracing the clock, the flap runs at 10:28 and 10:29 and the last tick is at 10:39.
  A regression that drops lone's `Offered` entry while lone is unplanned would start a wait at 10:29, fall due at 10:39 and add a fifth offer against `want`.
  This is not a defect.
- `module_quiet_test.go`, released-draft guard: `strings.HasPrefix(message.Body, "[autonomy] draft-offer")` matches both line forms `forwardLine` produces.
  The tick one window back makes lone and proj due on the next tick, so planning releases both and `offer`'s re-read must drop them.
  Without that recheck, the batched line `[autonomy] draft-offer: …` would trip the guard.
  This is not a defect.
- `autonomy-kind-draft-offer.md`, ordering: with "from this offer or another", the orch releases the first of two drafts that share a module label with no wait.
  The second then gets the first, now released and open, in its depends_on.
  This is the same order two separate offers gave.
  This is not a defect.
