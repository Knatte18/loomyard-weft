---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (D7, `_lym/discussion/decision-record.md`): the sentence claiming `refs/remotes/origin/HEAD` keeps its own reflog of 20036 entries is replaced.
  D7 now says the ref is a symbolic ref to the board's tracking ref whose own log is empty (`loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes, read this round),
  and that `git reflog show` falls back to `refs/remotes/origin/main`'s reflog while that own log is empty, which is why it printed the same 20,036 entries.
  The ref stays in D7's expiry list as a guard that acts on no entry today, and the one-repository sentence is kept.
  The fix's unverified fact was probed in a throwaway repository with git 2.53.0:
  `git reflog expire --expire=never --expire-unreachable=now` on the symbolic ref rewrote its own log and left its target's log untouched; D7 states that result.
  The self-check's wording corrections (below) are folded into this sentence.
- **F2** (D8 and D4): D8 now keeps the last outcome beside the job's stamp in the prime dobby's State record under the prime worktree's `.lym/beam/`,
  so the previous attempt is this machine's, and its bound reads at most one line per change of outcome on each machine that tries.
  D4's stamp sentence now says the job's stamp sits in the same State record as the cache trim's, `dobbyengine.State`, one per hub on each machine.
  Checked against `internal/dobbyengine/state.go:81-82`, `internal/dobbyengine/geometry.go:59-60` and `internal/dobbyengine/cachetrim.go:78-85`.

No test was added or changed; the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW: "that is why the two counts matched" pointed at counts D7 no longer stated. Fixed: the sentence now names the 20,036 entries it printed, as `refs/remotes/origin/main`'s did.
- fix-claims, LOW: "resolves the symbolic ref and prints `refs/remotes/origin/main`'s reflog" holds only while the symbolic ref's own log is empty. Fixed: D7 now says "with its own log empty, ... falls back to".
- fix-proposal: no findings.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
