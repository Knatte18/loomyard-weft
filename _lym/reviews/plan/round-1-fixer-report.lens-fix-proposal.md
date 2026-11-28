```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each fix the fixer carried out as the reviewer proposed it, looking for concrete cases where the proposal is wrong or breaks another part of the plan.

**MEDIUM: F7, card 7's `landingDeps` sentence and card 11's `queueBackstop` sentence**
- **Changed text:** "`UpstreamLacks` reads an absent `refs/remotes/origin/&lt;parent&gt;` as lacking the commit, as `localBranch.lacks` reads an unset upstream". Card 11 has the twin sentence, which reads an absent upstream ref as lacking the commit.
- **Summary:** the proposal treats every absent tracking ref as "lacks", but a pruned upstream also has no tracking ref, and the cited analogue reads that state the other way.
- **Concrete case:**
  1. The parent branch has an upstream configured, but origin deleted the branch and a fetch pruned `refs/remotes/origin/&lt;parent&gt;`.
  2. A standing mark then makes every lock taker write ledger landings for a branch that origin ended.
  3. The pusher's own read treats that branch as owing nothing.
- **Evidence:** `internal/fabricengine/pusherreads.go:79-88` returns `true` for `upstreamUnset` and `false` for `upstreamPruned` ("a pruned tracking ref reads level, so it lacks none").
- **Consequence:** a raw `refs/remotes/origin/&lt;parent&gt;` read cannot tell unset from pruned, so the plan cites `lacks` as precedent while departing from it. The seam should read the branch's upstream state the way `localBranch` does.

**LOW: F9, card 8's (old card 10) `fmt.Errorf("%w: %w: %w", ErrLockedCheckRefused, ErrRestoreRefused, err)`**
- **Summary:** wrapping a restore refusal in `ErrLockedCheckRefused` makes that sentinel's documented meaning false, and no card edits its doc.
- **Evidence:**
  - `internal/shedengine/errors.go:12` says it "marks a Run or Step that Shed.LockedCheck refused after the run lock was taken".
  - `internal/shedengine/doc.go:28` says "a refusal wraps ErrLockedCheckRefused".
  - `internal/shedverbs/spec.go:211` says `StepBusyKind` covers "ErrShedBusy and ErrLockedCheckRefused".
  - Card 8 lists `internal/shedengine/doc.go` only under Uses and does not touch `ErrLockedCheckRefused`.
- **Consequence:** after card 8, a restore refusal carries the LockedCheck sentinel while every doc of it still names only `LockedCheck`. The fix needs that sentinel's doc comment (and `doc.go:28`) under Edit, reworded to cover the restore hook.

**LOW: F2, card 9's (old card 8) "A `Conflicted` or `Held` link of the leader's own ... that leader builds no chain and frees the lock as for a needed session"**
- **Summary:** the proposal handles a Held own-link like a conflict, but a Held link means the chain base already holds the leader's work, which is the held path.
- **Concrete case:** on a rebuild after the parent moved during the gate (the row "a gate command that commits on the parent pair on its first run"), the new head can hold the leader's work. The leader then frees the lock and runs `mergeUnlocked`, and only its next pass under the lock reaches `landHeld`.
- **Evidence:** card 9's own `takeBatch` sentence sends a synced parent that holds the work to `landHeld`. The Held-at-build case is the same state reached later, and the proposal handles it differently.
- **Consequence:** an extra lock round trip and lock-free merge pass. Either wording works, but the two sentences disagree.

Tool calls made: none. My context already held `pusherreads.go:79-88`, the `ErrLockedCheckRefused` grep (`errors.go:12`, `doc.go:28`, `spec.go:211`) and every changed card.
