```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings and the finding sets.

Sets left unchecked: F6 (other comments resting on "never written after create"). F3 (other statements about lock-record pids). F1 (other host-side readers or writers of lock paths). F4 and F8 searches were rerun.

**Findings**

1. **MEDIUM: F4 missed bounded waits.** The concerned text is the new "Some waits still name no holder:" bullet in `_lym/landing/summary.md`, plus the unchanged refusals below. None of these waits names the lock's holder, and the bullet's three exceptions do not cover them:
   - `pairteardown/loop.go:102-137`: `awaitRunLockNamingHolder` runs a `runLockWait` of 2 minutes on the run lock. It names the running step's pid, or "an unknown process", and never calls `lock.HolderNote`, although the run lock's exclusive holder now records one.
   - `kwinplace/retile.go:83`: "placement lock %s not free within %s of waiting". `kwinplace/runner.go:302` returns `errScriptLockBusy` after `scriptLockWait`. The review's criterion, "other bounded lock waits", covers both.
   - `battencli/cancelmarker.go:148-156`: a bounded wait on the cancel lock refuses through `cancelMarkerRefusal` with no holder.
   - `battencli/cancelcmd.go:716-728`, refused at `pairteardown/cancel.go:116`: batten's driver and run lock waits tell the reader to find the holder with `lym tender status` or `ps`.

   Either append `HolderNote` to these refusals or list them in the bullet. As written, the bullet reads as the complete list of omissions and is not.

2. **LOW: the same bullet's first item may be too narrow.** It says "the short `lock.ProbeGrace` waits that report a second driver or daemon". The daemon waits use other bounds: `hubview/run.go:102` (`opts.LockWait`), `creelengine/server.go:164` (`wait`), `dobbyengine/loop.go:399` (`wait`) and `shedverbs/loop.go:282` (`lockGrace`). I did not read the values of those bounds, so I don't know which of them equal `ProbeGrace`.

3. **LOW: stale doc comment.** `battenshed/create.go:113` says "with a reason naming the lock path and the wait". The reason now also names the holder through `holderSuffix`.

I found nothing stale for F8: no "recorded no holder" text remains outside the unrelated push-lock record in `fabriccore/pushlock.go:29`. For F4's `PrimeLock` constructions, all of those in `wire.go` and `land.go` set `Holder`.

Tool calls (5):
1. Searched for the bounded acquire calls. My context held only the sites the review named.
2. Searched for stale holder statements and constructor callers. My context had no repository-wide search for them.
3. Searched for wait-ran-out messages. My context did not have them.
4. Read the other bounded-wait sites. My context had none of those spans.
5. Read the run-lock wait, the `HoldRecordsWriteLock` callers and the `cleanupcli` age loop. My context lacked all three; the `cleanupcli` loop judges `.scratch` children and needs no F5-style change.
