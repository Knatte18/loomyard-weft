```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced every change in the diff to a Goal point of the decision record and checked every Goal point for a change that builds it.

**Decisions.** The record holds a Goal section only. It has no `Added after Discussion` entries and no Rulings.
- **G1:** hold a hub-wide lock across Down's empty-server check and the kill.
- **G2:** hold the same lock across a session boot.
- **G3:** treat a session-listing error as "do nothing".
- **G4:** the doc comment at `lifecycle.go:871-872` saying Down never kills the server contradicts the code. It is to be corrected.

**Changes, each with the Goal point it traces to:**
- **C1** — `serverlock.go` `acquireServerLock` and `serverLockFileName`, plus Down taking the lock around `endSessionAndEmptyServerLocked` (`lifecycle.go:912-917`). Traces to G1.
- **C2** — `ensureServerAndSessionLocked` takes the lock after the capability probe and holds it via defer to return (`lifecycle.go:384-388`). Traces to G2.
- **C3** — Down's listing rule (`serverlock.go:57-63`): a listing error leaves the server up unless `IsNoServer` holds. A no-server error still takes the teardown branch. Traces to G3, with a narrowing (finding 1).
- **C4** — Down's doc comment (`lifecycle.go:877-878`). Traces to G4.
- **C5** — The `DownResult.EndedServer` doc, the `Geometry.LogsDir` doc, and the `doc.go` invariants and BootArea passage. Forced by C1, C2 and C3, which make the old text stale.
- **C6** — Down's kill-session, listing and kill-server moved from `lifecycle.go` into `endSessionAndEmptyServerLocked`. Forced by C1, since the lock span became one call. The `filelength_test.go` ratchet entry dropping 1299→1278 is forced by `PATTERN-file-length`, as the file shrank to 1278 lines.
- **C7** — Test changes, all forced:
  - In `lifecycleplan_test.go`: the `NoServerAnswersTheListing` and `ListingFails` rows are forced by C3; the per-row lock assertions are forced by C1.
  - The removed `TestDown_WritesTheDiscoverStopWhenTheSessionListingFails` is forced by C3. Its bare `errors.New("no server")` is not `IsNoServer`, so it would now leave the server up.
  - `serverlock_test.go` is forced by C2.

**Goal points, each with the changes that build it:**
- **G1:** C1, C6, and C7's lock rows.
- **G2:** C2 and `serverlock_test.go`.
- **G3:** C3 and C7's new rows. Not built word for word; see finding 1.
- **G4:** C4 and C5.

No change traces to nothing. The unchanged `EndSessionByName` and `endServerWithoutReedSessionLocked` are not in scope: the Goal names only Down's check and kill, and a session boot. They are no finding.

**Findings**

1. **LOW · scope · `internal/reedengine/serverlock.go:57`** — The Goal says "treat a listing error as do nothing". The diff still takes the full server-teardown branch on a listing error that `IsNoServer` matches: discover stop, kill-server, `ensureServerGone`, socket-file removal. No record entry or `Pattern-Departure:` trailer licenses that narrowing.
   - Evidence: the Goal text is at `_lym/discussion/decision-record.md:8`. The branch is at `serverlock.go:57-63`. The `NoServerAnswersTheListing` row at `lifecycleplan_test.go:58` (diff line 201) pins `wantEnded: true` and `wantMarker: true`. The summary's "No-server listing still tears down" names the writer's own reason, which is not a ruling.
   - Fix: get the parent's ruling to keep the no-server carve-out. Otherwise make every listing error, no-server included, skip the teardown.

I made no tool calls and created no throwaway repositories.
