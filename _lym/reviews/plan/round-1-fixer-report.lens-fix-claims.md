```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD (fix-claims lens).

No findings.

Claims I checked against the code:
- **Card 9, `relay`:** the claim that creel's reply verb refuses neither a settled original nor one already replied to holds. `Store.ReplyWith` (`internal/creelengine/verbs.go:332-356`) refuses only an id missing from the pool and a sender that is not the holder. `relayReplyCheck` (`verbs.go:413-426`) refuses nothing on settle state. The `eventUnanswered` fold (`fold.go:516-519`) only sets `msg.Unanswered`, so a settled message stays in the pool. "Ended unread" corresponds to the journal's `eventExpired` and `eventAged` (`journal.go:32-33`).
- **Card 4:** the claim that card 4 adds nothing to `verbs.go` holds. Its Edit targets sit in `server.go`, `protocol.go`, `fold.go` and `sweep.go`. Verb constants live in `protocol.go` and event constants in `journal.go` and `chase.go`, so none of them lands in `verbs.go` or `fold.go`.
- **Card 3:** removing `fold.go`'s ratchet entry matches the guard's `ListedShrankToCap` row (`cmd/lym/filelength_test.go`). `fold.go` is 1004 lines, and moving `LogEntry` with `TypesInject` (about 57 lines) leaves it near 947 before card 3's small additions.
- **Card 5:** a parent beam with no worktree directory does make `hubgeom.DobbyGeometry` fail (`internal/hubgeom/dobbygeom.go:34-35`). `logger.Debug` is already used in `orchroute` (`live.go:69`).
- **Card 6:** `internal/creelcli/cli.go` is 980 lines, as stated.
- **Card 10:** `dobbyengine/doc.go` has passages on `Deps.Notice` (line 423), `Triage.Post` (line 655) and `KnockOff.Orch` (line 292), so the rewrite it names has real targets.

One claim I could not check: that the move of the three push-summary functions offsets card 10's seam wrapping in `dobbydeps.go`. It is an estimate of code not yet written, not a fact about the code at HEAD.

Tool calls (3):
- `verbs.go` 360-380 and `relayReplyCheck`, `settleUnansweredLocked`, and `dobbyengine/doc.go` mentions of Triage, KnockOff and Orch: needed for the relay-refusal and doc.go claims.
- Where the verb and event constants live, the `eventUnanswered` fold, and line counts of `fold.go`, `protocol.go` and `journal.go`: needed for card 4's "adds nothing to `verbs.go`" claim and the settled-message claim.
- The journal's event list: needed for the "ended unread" claim.

I created no throwaway repositories.
