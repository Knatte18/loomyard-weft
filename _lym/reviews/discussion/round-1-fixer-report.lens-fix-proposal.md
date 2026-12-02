```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each as-proposed fix in the round-1 change set (fix-proposal lens).

Proposals checked: F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12, F13, F14, F15, F16.

1. **MEDIUM — D6, the new transition rule ("On the first tick that reads `full` after a tick that read another level…") (F4).**
   The rule reads only the level the prime resolves to, but D6 makes a note a bug note by its own chain: "whose `beam.autonomy` resolves to `full` through `dobbyengine.LookupAutonomy` over its board chain."
   Concrete case: the prime stays `full` while a beam is at `true`, and notes are filed under that beam. They are not bug notes, so they never enter the seen set. When the beam switches to `full`, the prime's level has not changed, so nothing is held. Every one of those notes is listed `new` and becomes due at once, which is the backlog F4 meant to stop.
   The transition has to be judged per note, or per chain, not on the prime alone.

2. **MEDIUM — D9, the new replay bullet ("fabric returns the replay's lost and refused changes to the board caller that ran the pull…") (F8).**
   Many processes that pull Bolt are not board callers. `PullThenCommitWritten` and Bolt pull/sync are called from `internal/fabriccli/fabric.go`, `internal/hubreconcile/walk.go`, `internal/battenshed/land.go`, `internal/adoptcli/caller.go` and `internal/battencli/catchup.go`.
   When one of those pulls replays a local board commit and loses or refuses a value, no board caller is there to append. So "A local board change a Bolt replay reports lost or refused" writes no event in exactly those cases, and the bullet claims coverage it does not give.

3. **LOW — D9, the first bullet's exclusion ("every pulled write through `Board.writePushed`…") (F12).**
   Owner claims do not go through `writePushed`. `boardengine.SetOwners` (`internal/boardengine/ownerset.go:134`, `:177`) calls `bolt.PullThenCommitWritten` directly.
   F12 asked for owner claims to be named as either evented or excluded. They are still neither, and because they commit outside the write section, the "every committed board write in the board's write section" rule does not reach them. That leaves takeovers between machines unrecorded, and the decision does not say so.

4. **LOW — D8, "commits its line in the same hold, staging the event file alone" (F9).**
   The decision does not say what happens when that commit fails but the line has already been written, for example when the git index is busy. The line stays dirty, which is the case F9 meant to rule out. It is also unclear whether that counts as a "failed append", and the sentence "a pulled board write never meets a dirty event file that write did not leave" then does not hold.

The other proposals held up: F2, F3, F5, F6 (`DobbyProgram = "DOBBY"` exists, `internal/orchcli/notify.go:25`), F10, F11, F13, F14, F15 and F16. The bounded wait in F7 also holds, since `PullThenCommitWritten` fetches before it takes the lock (`bolt.go`, where `fetchForPull` runs before `runPull`).

No throwaway repository was created.

Tool calls:
- grep for the dobby creel sender name, the pull lock order, the callers of `writePushed`, the hub-wide config lock, and Bolt pull callers: the context held none of these.
- grep of `ownerset.go`, `runPull`'s lock, and the DOBBY constant: needed to settle whether owner claims bypass `writePushed`, and the sender stamp.
