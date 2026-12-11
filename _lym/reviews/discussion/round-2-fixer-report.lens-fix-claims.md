```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked every claim the fix added or rewrote in D7, D8 and D4 against the code at HEAD and against git 2.53.0.

**LOW.** D7's new sentence says `git reflog show refs/remotes/origin/HEAD` "resolves the symbolic ref and prints `refs/remotes/origin/main`'s reflog". That only happens while the symbolic ref's own log is empty.
- Evidence: I set up a throwaway repository with git 2.53.0 where `refs/remotes/origin/HEAD`'s own log held 1 entry and `refs/remotes/origin/main`'s held 2. `git reflog show refs/remotes/origin/HEAD` printed only the 1-entry own log (`refs/remotes/origin/HEAD@{0}`), not main's.
- In the live store the own log is 0 bytes, so it held there and explains why the counts matched. As a general statement about git, though, it is too broad.
- Suggested wording: "with its own log empty, `git reflog show refs/remotes/origin/HEAD` falls back to `refs/remotes/origin/main`'s reflog".

These claims hold:
- **D7, own log empty.** `loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes, and the ref is a symbolic ref to `refs/remotes/origin/main`. The fixer's earlier output showed both.
- **D7, the probe sentence.** `git reflog expire --expire=never --expire-unreachable=now refs/remotes/origin/HEAD` emptied the symbolic ref's own log (1 → 0 lines). It left the target's log at 2 lines, even though that log held an entry its tip no longer reaches. The fixer's own probe could not tell this apart because all its target entries were reachable; this test does.
- **D8 and D4, where the stamp lives.**
  - `State.CacheTrim` lives in the State record (`internal/dobbyengine/state.go:81-82`).
  - `StatePath` is under the worktree's `.lym/beam/` (`internal/dobbyengine/geometry.go:59-60`).
  - So "the prime dobby's State record under the prime worktree's `.lym/beam/`" holds, and so does "one per hub on each machine".

Throwaway repository I created and removed: `.scratch/gitcheck-fix-claims`.

Tool calls:
1. One Bash probe in that throwaway repository, testing `reflog show` and `reflog expire` on a symbolic remote ref that has its own log and an unreachable target entry. My context only had the fixer's weaker probe, in which every target entry was reachable.
