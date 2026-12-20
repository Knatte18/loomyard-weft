# Read heddle's store without the Bolt lock when its files are whole

A session launch reads heddle's store twice, once for the passages appended to the system prompt and once for the file entries the launch manifest lists.
Each read took the Bolt checkout's write lock and gave up after 30s.
That lock serialises every write to the Bolt checkout, so a writer holding it past the wait made the read fail:
the session then launched without its file entries, or, had the first read failed, without its passages.

`Renderer.read` in `internal/heddleengine` now loads the store files without the lock first.
A store save replaces each file whole by rename, so a read that finds every file it loads present, not blank and decoding has seen a whole store, and it is kept.
Only a read that finds `heddle.json`, or the override file while the override setting is on, absent, blank or undecodable reads again under the lock, with the same wait and refusal as before.
That is the state a git operation rewriting the file in place can leave behind for a moment.
Every caller of the read benefits: the session launch's passages and file entries, `Show` and `Render`.

Closes #526

## Design decisions

- **Lock-free first, locked fallback.** The lock guarded against reading a file a git operation had caught in mid-move.
  A blank, absent or undecodable file is the only trace such a read can leave, so only that case pays for the lock.
  A hub with no `heddle.json` still reads under the lock, as before.
- **The holder of the lock is not named.** The report quoted only the timeout, which does not say which writer held the lock.
  With the store read no longer waiting on it in the normal case, the launch no longer depends on which writer it was.
- **Tests.** The held-lock row in `TestRender` now renders over a whole store with the lock held, and reads its file entries, before blanking the store and asserting the refusal.
  The CLI's held-lock refusal step removes `heddle.json` first, since a whole store no longer waits on the lock.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
