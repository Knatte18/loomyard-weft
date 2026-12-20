---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "When the lock wait runs out, `Renderer.read` now calls `ReadLayers` again without the lock and keeps its layers unless it errors. A hub with no heddle.json, or with heddle.lym_override on and no override file, waits out the lock and then renders. `ReadWaitsForTheBoltLock` pins both waits, and `HeldBoltLockFailsOnlyARenderWhoseStoreDoesNotRead` pins the blank store rendering after the wait and the refusal over an undecodable store."
  - id: F2
    status: open
    answer: "The rulings narrow F2 to a rewrite of read's doc comment. The comment at internal/heddleengine/render.go:182 still says such a read saw the old store or the new, and it mentions neither the mid-replay checkout nor heddle.yaml caught mid-rewrite."
  - id: F3
    status: open
    answer: "The parent holds this finding, and no Added after Discussion entry settles it. The rulings arbiter-r1-827d24 and parent-cdd87b accept the gap, but the held rule resolves a finding only by quoting an added entry's title, so it is carried."
  - id: F4
    status: resolved
    answer: "With the Bolt lock held, `HeldBoltLockFailsOnlyARenderWhoseStoreDoesNotRead` turns heddle.lym_override on, saves a whole override file and renders with a one-hour lock wait that `requireFinished` would time out on, then checks the tuned text. `ReadWaitsForTheBoltLock` checks that an absent override file with the setting on still blocks. Dropping `overridesWhole` from `whole` fails the second check, and making a whole override file force the lock fails the first."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/heddleengine/render.go#read
    summary: "read's doc comment still claims a lock-free whole read saw the old store or the new. A Bolt pull's replay (ActionReplayPick resets onto upstream, then cherry-picks) leaves origin's heddle.json whole in the checkout until the local commits are re-applied. A heddle.yaml caught mid-rewrite falls back to the template and drops the override layer while whole stays true. The ruled doc rewrite did not land."
    fix: "Carries the rulings arbiter-r1-ce343d and parent-f673c6, quoted: \"the fixer rewrites read's doc comment in internal/heddleengine/render.go to drop 'such a read saw the old store or the new' and to say a whole read can also see a Bolt pull's mid-replay checkout (origin's heddle.json before the local commits are re-applied) and a heddle.yaml caught mid-rewrite, which drops the override layer. No new lock is built.\" In the doc comment of `Renderer.read` (internal/heddleengine/render.go:179-187), replace the line `// a store save replaces each file whole by rename, so such a read saw the old store or the new.` with a line saying a store save replaces each file whole by rename, so the read never sees a half-written save. Then add a line saying a whole read can also see a Bolt pull's checkout mid-replay, holding origin's heddle.json before the local commits are re-applied, or a heddle.yaml caught mid-rewrite, which drops the override layer. Leave the code unchanged."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: decision
    location: internal/heddleengine/render.go#read
    summary: "The goal's first point, to find what holds the Bolt checkout lock for that long, is not built. The `stayed locked` refusal names only the wait. The rulings accept the gap, but the parent holds the finding and no Added after Discussion entry records the drop."
    fix: "Two choices for the parent. (a) Accept the gap as rulings arbiter-r1-827d24 and parent-cdd87b already do, with the board note heddle-launch-la-followup-827d24 carrying the work. The record takes no new Added after Discussion entry once a Code-Review round has run, so the parent's ruling stands as the record. (b) Build it: have the `stayed locked` refusal in `Renderer.read` (internal/heddleengine/render.go:207) name the lock's holder. Unverified: whether internal/lock records a holder's pid or command. I did not read that package, so (b) may first need it to record one."
---

### [MEDIUM] read's doc comment still claims a whole read saw the old store or the new

**Location:** internal/heddleengine/render.go#read

**Issue:** This carries F2.
The rulings arbiter-r1-ce343d and parent-f673c6 chose option (a), which asks only for a rewrite of the doc comment.
Line 182 still reads `a store save replaces each file whole by rename, so such a read saw the old store or the new.`, and the comment mentions neither the replay window nor heddle.yaml.
The ruling's premise holds in the code.
`ActionReplayPick` in internal/fabriccore/replay.go resets the checkout onto the upstream SHA and then cherry-picks the local commits.
Between those steps heddle.json is origin's file: present, not blank and decodable, so `readLayers` reports it whole and `read` keeps it without the lock.
`LoadConfig` goes through `configengine.LoadOrTemplate`, so a heddle.yaml caught absent reads as the template, which leaves `LymOverride` false.
`readLayers` then skips the override file, and `whole` stays true.
The other claims in the comment match the code:
the lock-free first read, the locked re-read when a file is absent, blank or undecodable, the post-wait lock-free read that is kept unless it errors, and the refusal naming the read's cause and `lym heddle render`.

### [MEDIUM] The Bolt lock's holder is still not found

**Location:** internal/heddleengine/render.go#read

**Issue:** This carries F3.
The board entry's first point under `What to do` is "Find what holds the Bolt checkout lock for that long."
The refusal at render.go:207 says the checkout `stayed locked for %s and the store did not read`, and the holder is still not named.
The change description's `The holder of the lock is not named` bullet declines the point on the ground that the launch no longer depends on the holder in the normal case.
The rulings arbiter-r1-827d24 and parent-cdd87b accept that gap and file the follow-up note.
The finding is held by the parent, and the review rules resolve a held finding only by quoting an Added after Discussion entry's title.
The record has none, so the finding is carried for the parent to close.

## Focus answers

- **Hub with no heddle.json, and heddle.lym_override on with no override file, under a held lock.**
  `loadFile` reports an absent file as `whole` false with no error, so the first read falls through to the lock.
  Once the wait runs out, `ReadLayers` reads again: the absent file gives an empty store, or no overrides, and the layers are kept.
  `Render`, `Passages` and `FileEntries` all go through `read`, so passages and file entries both reach the session, each after one full wait.
  An undecodable heddle.json still refuses on every path.
  The first read errors, and then either the locked `ReadLayers` returns the decode error,
  or, when the wait runs out, the post-wait read returns it wrapped in the `stayed locked` refusal.
  An undecodable override file is no refusal:
  it sets `OverrideWarning`, as before the diff, after a wait on the lock.
- **States a lock-free read can see mid-replay.** See the first finding.
  A git checkout that rewrites heddle.json in place can leave it absent, blank or truncated.
  `loadFile` treats the first two as not whole, and a truncated file fails to decode, so all three take the lock.
  Only the whole intermediate states, origin's store mid-replay and heddle.yaml read as the template, get past the check, and the comment does not say so.
- **Finding the lock holder.** See the second finding: the rulings accept the gap, but no added entry records it.
- **Held-lock assertions.**
  In `HeldBoltLockFailsOnlyARenderWhoseStoreDoesNotRead`, the one-hour wait over a whole store and override file fails through `requireFinished` if the lock-free path is lost.
  The undecodable step asserts both `does not decode` and `lym heddle render`, so it fails if the refusal drops the read's cause or the way forward.
  The CLI step `RenderRefusesWhileTheBoltLockIsHeldOverAnUndecodableStore` fails if the post-wait read stops refusing an undecodable store.
  It also removes the store afterwards, so later steps keep the hub with no store they ran over before.
  The override file's term in `readLayers` runs with heddle.lym_override on in both directions, as the F4 answer says.
  One gap is left, below the bar for a new finding in an incremental round.
  No assertion pins that a blank heddle.json takes the lock.
  The blank-store step passes whether a blank file counts as whole or not, since both paths end in the same render.

## Rejected

- The `Loosened-Check:` trailers on 031715aaf name the test `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole`, which a later commit renamed, and the step `RefusalsLockAndSyncOnAFreshHub`.
  Neither change loosens a check.
  The old assertion pinned the refusal the board entry asks to remove, and the refusal is still asserted over an undecodable store.
- `whole = whole && overridesWhole && err == nil` in `readLayers` repeats a test, since `loadFile` already returns `overridesWhole` false with every error.
  It is harmless, and it is no BLOCKING defect, so this incremental round raises nothing on it.
