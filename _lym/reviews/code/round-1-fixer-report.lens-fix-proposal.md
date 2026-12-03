```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F1–F4) that the fixer carried out as proposed.

**1. BLOCKING: F1's gate, "the hub-wide step ran, so the list is committed", is false for most dirty boards**
- Changed text: `reconcileWorktree`'s `listCommitted`, passed as `!hubWideSkipped` in `walkHub`; the `reconcileWorktree` doc comment; `internal/hubreconcile/doc.go` "Moved keys"; the `PATTERN-config-layers.md` sentence; the "Held renames" paragraph in `summary.md`.
- A dirty board does not by itself skip the hub-wide step. `BoltPullRule` (`internal/fabriccore/boltpull.go:92-97`) returns with no action when the board has no upstream or is not behind it (`len(facts.Behind) == 0`). `BoltSkipDirty` arises only when a fast-forward or replay is attempted and refused (`:152-161`).
- Concrete case: the board is up to date with its upstream, or has none. The committed `claude.yaml` lists `[A]`, an uncommitted edit lists `[A, C]`, and the prime holds `account: 3`.
  - The hub-wide step runs.
  - `addRenamedAccountLetters` reads the working list, finds `C` present and writes nothing, so `claude.yaml` is not among the committed paths (`judgeWrittenPaths` stages only written ones).
  - `hubWideSkipped` is false, so `listCommitted` is true and the prime commits `account: C` while the committed list lacks `C`.
- This is F1's own defect, still shipping. The review's premise "a board that is dirty skips the hub-wide step" holds only for a board that is behind.
- The new test does not catch it. Its dirty-list walk is skipped because the fetch fails, and it runs `checkout --` on `claude.yaml` before the walk that runs the hub-wide step.
- `carryMovedRunSettings` reads the same working list under the same `!hubWideSkipped` condition, so a board entry's `account` is exposed too.
- A change that holds would judge renames against the list at the board's HEAD, or hold numbers while `claude.yaml` differs from HEAD.

**2. LOW: under F1's proposal a pair call can leave a number unrenamed until the next build, and the new doc comment implies a retry**
- Changed text: `walk.go`, the `reconcileWorktree` doc "Such a number stays, and the worktree is reported skipped so a later walk renames it"; `reconcilePair` passing `false`.
- `reconcilePair` discards `skipped` and never touches the stamp. `reconcileTaskPair` (`internal/battencli/wire.go`, about line 355) makes this call for a freshly created task pair "whatever the hub's build stamp says".
- With a current stamp, a pair that forked a legacy number gets no retry until a new build or some other cause of a stale stamp. Before the fix, the pair call renamed it when the list held the letter, or when the hub set no list.
- The value still loads, so nothing breaks at launch.

**F2, F3, F4:** no findings.

Throwaway repositories created: none.

Tool calls (4 of 6):
1. Read `PullThenCommitWritten` and `runPull` in `bolt.go`: the context had only the reviewer's mention of `BoltSkipDirty`.
2. Searched for pair-call callers and read `hubreconcile/accountletters.go`: neither was in context.
3. Read the `reconcileTaskPair` site in `wire.go` and searched for `BoltPullRule`: the caller's purpose was not in context.
4. Read `BoltPullRule`, `BoltPullVerdict`, `readUpstream` and `judgeWrittenPaths`: the condition for the dirty skip was not in context.
