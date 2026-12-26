```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness of the diff's changed functions, branches and error paths.

**List: branch, case run, result**

`pullCodeNext` (`internal/fabriccore/pull.go`):
- Head equals upstream: ends before the new reads. Correct.
- `WarpAheadErr` set: ends, and the verdict is stage `classify`. Correct.
- Ahead, rewrite unread: asks `FieldWarpRewrite`. Correct.
- Ahead, `RewriteErr` set: `Rewound` is false, so the flow ends at the "keeps the head" case. `pullCodeVerdict` still reports stage `reflog`, so the error is not swallowed. Correct.
- Ahead, not rewound: ends with no action. Correct.
- Ahead and rewound, task branch: dirty, fast-forward (false, since head is strictly ahead), rewrite already read, prime, branch, then `PullRefusalRewound`. Correct.
- Ahead and rewound, prime, all local commits once pushed: rebuild, anchor, reset. Same as before the diff.
- Ahead and rewound, prime with one commit never pushed: `Unreached`, refused, nothing lost. Correct.
- Not ahead (behind, or both sides moved): the old order. Correct.

`readWarpAhead` (`internal/fabricengine/pull.go`):
- No upstream or detached HEAD: already stopped by `ResolveErr`. If the state changes in between, `HeadUpstreamRef` errors and the stage is `classify`. Correct.
- Empty reflog (`earlier` nil), local ahead: `RewriteNone`, reads level. A real rewind with a lost reflog also reads level, but no commit is moved or lost. Correct.
- Reflog holding only the current value: that value is filtered out, `RewriteNone`, level. Correct.
- Reflog read failure: returned with its cause and stage `classify`. Correct.
- Push of exactly `WarpHead` completed before the reflog read: the re-read upstream equals the head, so ahead, not rewound, level. Correct.
- Push completed between the reflog read and the upstream read: the upstream is newer than every earlier value, so no rewind. Correct.
- Upstream now past the older `WarpHead`: incorrect, see finding 1.
- Reflog read between another push's reflog append and its ref rename: incorrect, see finding 2.

`readWarpRewrite`: a nil `earlier`, and a `classifyRewrite` error (facts left false, error kept). Correct.

`AheadByOnly` (`internal/fabricengine/landing.go`): untracked branch, level branch, failed branch read. All as before. Correct.

`pullCodeVerdict`: `RewriteDetected` stays false when an ahead branch ends level. Correct.

**Findings**

1. LOW, design, `internal/fabricengine/pull.go:535`. `readWarpAhead` refreshes `WarpUpstream` but leaves `WarpHead` at the older read, so a prime that was never behind can reach a hard reset.
   - Case: origin is at U0 and the head is read as L1. Another landing commits L2, and L2 is pushed and recorded before the re-read.
   - The upstream is now L2 while `WarpHead` is still L1. `WarpAhead` is false, and `FastForward` (L1 in L2) is true, so the flow resets to L2 with `Expect` L1.
   - If the real head is L2, the reset moves nothing, but the pull reports `WarpAdvanced`.
   - If a third landing L3 has been committed, the reset drops it from the branch. An uncommitted landing step gives `ErrWarpDirty`, which halts the run.
   - `Expect` guards nothing. It only feeds the mutation record and the took-in event.
   - The window is small: it needs a commit and a completed push between two adjacent reads. That is why this is LOW.
   - Fix direction: re-read `WarpHead` after the upstream in `readWarpAhead`. The local head then holds any upstream this machine pushed, and the branch reads as ahead.
   - Evidence: `internal/fabricengine/pull.go:503-505`, `:535-538`, `:355`; `internal/fabriccore/pull.go:328`, `:352-356`; `internal/fabricengine/destroy.go:2419-2428`, `:2511-2518`.

2. LOW, design, `internal/fabricengine/pull.go:530`. Reading the upstream after the reflog does not fully close the false rewind, because the push record writes the reflog entry before it moves the ref.
   - A pull that reads both between the append and the rename sees L1 in the reflog and U0 as upstream.
   - `ClassifyRewrite` then answers rewound with L1 dropped. In the prime L1 counts as reached by the reflog, so if no other commit is unpushed the prime is reset to U0. A task branch is refused as rewound.
   - No commit is lost, since origin holds L1 and the next pull fast-forwards. The local landing is undone until then.
   - The window is one rename wide, and the old code had a wider one. The commit message's claim that such a push "no longer reads as a rewind by origin" is therefore too strong.
   - Fix direction: read the reflog and the upstream under one hold of the remote-refs lock, `HoldRemoteRefs`. `recordPush` takes that lock for the whole ref move.
   - Evidence: `internal/gitrepo/trackingwrites.go`, `updateTrackingRefInProcess` (`appendReflogEntry` precedes `os.Rename`); `internal/gitrepo/pushdestination.go`, `recordPush`; `internal/fabricengine/pull.go:530-538`.

**Tool calls**
1. `internal/gitrepo/trackingwrites.go` and the users of the remote-refs lock: my context lacked the order of the reflog and ref writes.
2. `ResetHard`, `resetHardTo` and `recordPush`: my context lacked whether the reset checks `Expect` and whether the push record is locked.

I created no throwaway repository.
