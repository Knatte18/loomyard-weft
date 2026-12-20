---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/heddleengine/render.go#read
    summary: "Two normal, lasting hub states still wait on the Bolt lock at every launch: no heddle.json yet, and heddle.lym_override on with no override file yet. In both, the issue's 30s failure stays open, and Passages failing first leaves the session with neither passages nor file entries."
    fix: "In `Renderer.read` (internal/heddleengine/render.go), when `lock.AcquireWriteLockWithin` reports not acquired, run `readLayers(boltDir)` again without the lock and return its layers when its err is nil, whatever whole says. A file still absent or blank after the full wait is a lasting state, not one caught mid-move. Keep the existing refusal only when that second read returns an error, e.g. an undecodable heddle.json. Update read's doc comment to match. Update the tests: in `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole` (internal/heddleengine/render_test.go), phase 2 writes undecodable bytes such as `{` in place of nil so the refusal assertion still holds, and add an assertion that a blank store with the lock held renders after the wait. In internal/heddlecli/cli_integration_test.go `RenderRefusesWhileTheBoltLockIsHeldOverAnAbsentStore`, write an undecodable heddle.json in place of removing it, and rename the step. Unverified: that each moved assertion still fails once the code it covers is broken."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/heddleengine/render.go#read
    summary: "The lock-free read can keep a whole but intermediate store. A Bolt pull's replay resets the checkout onto upstream and only then re-applies the local commits, all under the board write lock. In between, heddle.json is origin's file: whole, but missing local entries. heddle.yaml rewritten mid-read falls back to the template's lym_override false, so the override layer drops with whole still true. read's doc claim that such a read saw the old store or the new is false."
    fix: "Two choices for the parent. (a) Accept the window: rewrite `read`'s doc comment in internal/heddleengine/render.go to say a whole read can also see a Bolt pull's mid-replay checkout, origin's store before the local commits are re-applied, and drop the claim that it saw the old store or the new. (b) Build what is missing: a short lock that every rewrite of the Bolt working tree (fabricengine's replay pick, by-entry apply and restore, plus heddle's saves) holds, and that `read` takes in place of the board write lock. That reaches into internal/fabricengine and its PATTERN-fabric-boundary rules, beyond this diff's files."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/heddleengine/render.go#read
    summary: "The goal's first point is to find what holds the Bolt checkout lock for that long. The diff does nothing toward it: the refusal still names only the wait, and the change description declines the point with no Added after Discussion entry recording the drop."
    fix: "Two choices for the parent. (a) Accept the gap with a ruling, on the grounds that the lock-free read makes the holder matter only on the fallback path. (b) Build it: name the lock's holder in the `stayed locked` refusal of `Renderer.read`. Unverified: whether internal/lock records a holder's pid or command in the lock file. I did not read it, so (b) may first need that package to record one."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/heddleengine/render_test.go#TestRender
    summary: "No test pins the override file's share of whole in readLayers. With the lock held, a hub with heddle.lym_override on and a whole override file must render lock-free with the override text. Dropping overridesWhole, or ANDing it wrongly, would break no test."
    fix: "In `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole` (internal/heddleengine/render_test.go), add an assertion with the Bolt lock held: switch heddle.lym_override on in the fixture's Bolt config, save a whole override file for a shipped slug, and check that Render succeeds and the rendered file carries the override text. Unverified: whether newRenderFixture already supports setting heddle.yaml. If it does not, write the base config file under the fixture's Bolt `_lym/config/heddle.yaml`."
---

### [MEDIUM] A hub with no heddle.json, or with overrides on and no override file, still fails the launch on a held lock

**Location:** internal/heddleengine/render.go#read

**Issue:** `loadFile` returns whole false on `os.ErrNotExist` (store.go:206-207).
`readLayers` ANDs in the override file's whole when `lym_override` is on.
A hub with no repository entry yet, or with overrides switched on before the first override, therefore always takes the locked path.
In those hubs a board writer holding the lock past 30s still fails `Passages`, then the launch, exactly as issue #526 reports.
The change description concedes the first case.
The goal's fallback, "retry before launching a session without the entries", is not built for these states either.
Lens code-scope's finding 2 reports the same gap and is merged here.

### [MEDIUM] The lock-free read can keep a mid-replay store

**Location:** internal/heddleengine/render.go#read

**Issue:** `ActionReplayPick` "resets the checkout at Path onto SHA, the upstream, and cherry-picks Commits, oldest first" (internal/fabriccore/replay.go:36).
The by-entry apply then rewrites heddle.json, and on a conflict `ActionReplayRestore` puts the start tip back.
All of this runs under the board write lock (fabricengine/replay.go:554, bolt.go:496-504), which a whole read no longer waits for.
Origin's heddle.json between reset and apply is present, not blank and decodes, so `read` keeps a store that lacks the local commits' entries.
`heddle.yaml` is read in the same unlocked pass, but it counts for nothing in whole.
Absent mid-rewrite, it falls back to the template (`lym_override: false`), so the override layer drops silently.
The window is short, so the trade-off is the parent's call.

### [MEDIUM] Finding the lock holder, the goal's first point, is not addressed

**Location:** internal/heddleengine/render.go#read

**Issue:** The goal says "Find what holds the Bolt checkout lock for that long."
The diff does not identify, log or name the holder; `_lym/landing/summary.md` declines it under "The holder of the lock is not named".
The record holds no `Added after Discussion` entry dropping that point.

### [LOW] The override file's share in whole is untested

**Location:** internal/heddleengine/render_test.go#TestRender

**Issue:** The held-lock row covers a whole heddle.json and a blank one, with overrides off.
No row drives `readLayers` with `lym_override` on, so a regression in the `overridesWhole` term passes every test.

## Rejected

- Lens code-affected-set F1 (`Renderer.BoltLockWait` doc at render.go:67 stale): the doc gives the wait's length whenever a read waits, which stays true on the fallback path, so it does not contradict `read`'s new contract.
