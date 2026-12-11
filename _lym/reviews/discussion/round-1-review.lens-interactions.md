```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that act on the same state.

**Pairs checked**
- D5 step 4 (leased push) × D6 (last-held tip read from the tracking-ref reflog) on the machine that rewrites: **broken** (F1).
- D5 step 5 (rewriter realigns through D6) × D5's claim that a local commit made between steps 2 and 5 is "no loss": **broken** (F1, same cause).
- D6 twin case × D6 move case × the AC row "a squash with none, moved": **broken** (F2).
- D4 hourly retry × D5 step 2 (continue only when local equals origin) × D8 (one event line per attempt): **broken** (F3).
- D6 (nothing expires the entry the verdict reads until realign) × D7 (expiry after realign): held.
- D7 expiry × the next day's squash (D6 needs a last-held tip in the new history): held. D7 drops only entries that name the old history, and the post-realign entries stay.
- D2 stable folded ids × D3 re-parenting × D6 twin by tree, message, author and dates: held.
- D2 idempotence × D4 "no prime owner, every machine tries" × D5 lease: held. Losers get a lease refusal or a step-2 mismatch, then find nothing to fold once realigned.
- D5 (no board lock on steps 1–4) × D6 mover (board write lock and push lock, judges again): held.
- D6 replay's limited ended set × Constraint on `fabriccore.EndedSetNext`: held.
- D1 scope (board branch only) × D7 (expires the Bolt worktree's HEAD reflog only): held.
- D3 tree check × D5 bound ("only with a tip whose tree equals the read tip's tree"): held.
- AC tier1 flow test × D5/D6: it fails on the rewriting clone per F1. The record has the rewriting clone realign but never states what that clone must end at, so F1 would show up only at implementation time.
- Constraint set-aside tag × AC "no old commit reachable from any ref or reflog": held. The test case has no conflict.

**Findings**

**F1 — BLOCKING, design. D5 steps 4–5 × D6 (decision-record.md, D5 and D6's first bullet).**
The rewriting machine's own leased push writes an `update by push` entry at the new tip onto its tracking ref. D6's tracking-reflog read cuts the list at the newest push entry, so it returns only the new squashed tip S. The local head is the read tip T, which does not descend from S. So no last-held tip is found, and the rewriting machine's Bolt falls through to `BoltSkipDiverged` and never realigns. The local commit D5 says D6 replays onto the new tip is not replayed either.
Evidence:
- `internal/gitrepo/push.go:418-432`: `UpdateRemoteBranchLeased` calls `recordLandedPush(dest, sha, false)`, and its doc says the tracking ref moves to sha afterwards.
- `internal/gitrepo/pushdestination.go:147`: `update-ref -m PushReflogSubject trackingRef sha`.
- `internal/fabriccore/rewrite.go:36-48`: `TrackingValues` stops at the newest push entry.
- `internal/fabricengine/reflog.go:12-14`: values start at the last push entry.

Fix: D6 states how the last-held tip is read past a squash push. One option is to read the entry before the newest push entry when that entry is the squash's own. Another is for D5 to hand the read tip to step 5 explicitly. Either way, the AC flow test checks that the rewriting clone ends level with origin.

**F2 — MEDIUM, consistency. D6 twin and move cases × AC row "a squash with none, moved" (decision-record.md, D6's third and fourth bullets; Acceptance criteria, D6 table row).**
The common case is a Bolt with no local commits whose last-held tip is inside the week. It has a twin on origin, and its tip's day is not folded, so D6 sends it to the twin case: a replay of zero commits onto origin's tip. The move case applies only when the tip's effective day was folded, which means a Bolt that fetched nothing for over a week. The AC row "a squash with none, moved" therefore matches the rare case, not the common one. The record does not say whether an empty replay through the existing replayers moves the branch.
Evidence: `internal/fabriccore/boltpull.go:93-100` handles "no local commits" by a fast-forward action, never a replay.

Fix: D6 makes the move case cover "local head is the last-held tip, and origin holds its twin or folded its day", and the AC rows name both cases.

**F3 — LOW, design. D4 retry × D5 step 2 × D8 (decision-record.md, D4's second bullet and D8).**
A prime Bolt that stays diverged from origin fails step 2 on every attempt. D4 retries it hourly, every day, without end. D8 writes one event line per attempt, so about 24 lines a day record the same refusal. No bound or way forward is stated for a Bolt that never matches origin.
Evidence: decision-record.md D4 ("tried again at a later tick of the same day, at most once an hour") and D8 ("one event record line per attempt").

Fix: D4 names what bounds the retries of a persistent mismatch, or D8 records only a change of outcome.

Tool calls:
1. `grep PushReflogSubject` and a read of `internal/gitrepo/pushdestination.go:95-150`: my context did not show whether the tracking-ref move after a leased push writes a reflog entry, or which subject it uses.

No throwaway repository was created.
