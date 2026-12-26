```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I list what each changed behaviour forces elsewhere, and whether the diff covered it.

**Per change, the affected set**

1. **`oslock.AcquireWriteWithin` now takes a free lock even with no wait left.**
   - Wrapper `lock.AcquireWriteLockWithin`: behaviour covered, doc comment not (finding 2).
   - Production callers: covered. None relies on a zero wait meaning "do not try".
     - `creelengine/server.go:159` returns before the call when its wait is zero or less.
     - `fabricengine/hubworkspace.go` sends a zero wait to the single-try function, so that branch is now redundant but still right.
     - `hubevents` and `hubreconcile` replace zero with a default, and `takeoverwrite.go` does the same.
     - The other callers seen pass positive bounds or a caller-set wait, for which one try is the better outcome.
   - Comments on the zero-wait case: `recordsgit.go:50` and `pairteardown/cancel_test.go:104` are corrected. `hubworkspace.go:245`, `teardownlock.go:63`, `pushanchored.go:212` and `fabriclayout/pushtypes.go:169` already said "one try" or "one attempt". A search found no comment that still states the old rule.
   - Tests: covered by the new row in `TestAcquireWriteLockWithin`.
   - Rule documents: the `oslock` mentions in `PATTERN-lym-files`, `PATTERN-leaf-packages` and `PATTERN-sole-parsers` say nothing about wait behaviour. Nothing to change.
   - Parallel implementation `lymnet/internal/filelock.AcquireWithin`: **not covered** (finding 1).

2. **`socketHolder.payOwed` clears the debt before the write.**
   - Sole caller `upkeep`: covered. The other users of `owed` are `oweStalled`, `hint` and `readLive`; their comments still hold.
   - Tests: `hintWriter.write` and `blockFor` changed meaning, and `blockFor` has one user, the changed row. `failFor` rows are unaffected, since a set failure still returns first. Covered.
   - Docs and patterns: my search found none that describes this order.

3. **`execution.buildClock`, a new field.**
   - Read only in `attemptBuild`. Production constructors at `run.go:112`, `run.go:208` and `farmbeside.go:123` use keyed literals and leave it nil, so the clock there is unchanged. Covered.
   - The other `withTimeoutMin` callers are untouched. `timeoutUnit` keeps its meaning for all its users.

4. **`runFallbackCase` lease expectation.** It matches the producer: `wholeSeconds` rounds up, over the median wall time of the run history. One row sets `keptOff`. Covered.

5. **`freePort`.** Callers are in `discovery_test.go`, `meeting_integration_test.go` and `relay_integration_test.go`. The machines there listen on 127.0.0.2, .3 and .4, which are the three addresses probed. 127.0.0.9 is only a source or a listed address. Covered.

6. **The creelengine, gitexec and testmain test edits.** They change no shared helper or signature. Nothing else is affected.

7. **Declared PATTERN changes, stencils, `Pattern-Departure:` trailers.** None declared, none touched, none present. Nothing to check.

**Findings**

1. **MEDIUM, design. `lymnet/internal/filelock/filelock.go:51-65` (`AcquireWithin`).**
   - Summary: the network module's own copy of the bounded acquire keeps the defect this diff fixes in `oslock`. It starts the timeout first and then calls `TryLockContext`, which makes no attempt once the context has ended, so a free lock can be reported as held.
   - Evidence: `filelock.go:52-58`; `tryCtx` in `gofrs/flock` returns `ctx.Err()` before its first try. Production callers are `lymnet/farmlisten/run.go:91` (250 ms) and `lymnet/farmserve/entry.go:133`.
   - Weight: those waits are far longer than the 5 ms that failed, so a hit is unlikely, and no listed flaky test traces to it. LOW is defensible.
   - Fix: make the same single try before the bounded wait. A zero-wait check on the free lock fits in `TestLocksExcludeEachOther`.

2. **LOW, consistency. `internal/lock/lock.go:49-51` (`AcquireWriteLockWithin`).**
   - Summary: the wrapper that nearly every caller uses does not carry the new guarantee. The diff added "A free lock is acquired however short wait is." to `oslock.go:136` only, so a reader of `lock` cannot tell what a zero wait does.
   - Fix: add the same sentence to the wrapper's doc comment.

**Outside my lens:** no commit in the range carries a `Root-Cause:` trailer, which the rubric's root-cause bullet asks for.

**Tool calls (3)**
- `farmbeside.go`, `run.go` constructors and the coverage-map report: my context showed only the matching lines, not whether `execution` is built with keyed fields or what the report's "zero wait" refers to.
- Search for zero-wait wording across code, docs and patterns: my context held only a narrower search.
- Search of docs and patterns for the lock and resync behaviour, users of `blockFor`, `payOwed` and `timeoutUnit`, and commit trailers: none of these had been searched as a set.

No throwaway repository was created.
