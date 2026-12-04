```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every sentence the fix added or rewrote that makes a claim about the code at HEAD.

**LOW: one claim about today's owed-flag rule is slightly off.**
- **Changed text:** card 8, Memory and when a line goes: "The owed flag keeps today's rule: a tick that finds it set and no fresh covered note clears it, so it outlives a tick only while a fresh covered note stands and its line failed to post."
- **Summary:** today's code keeps the flag past a tick in one more case. The flag is set, no fresh note stands, a probe tick's due line goes out, and that post fails.
- **Evidence:** in `internal/dobbyengine/triage.go`, `postTriage` drops the flag only on the branch where `!owed && (!d.probeDue || len(due) == 0)` (lines 200–205). When a probe has due notes, it falls through to `Post`, and a failed post returns before `s.Triage.LineOwed = false` (lines 208–216). The flag then stays with no fresh note. In that corner, "keeps today's rule" and "outlives a tick only while a fresh covered note stands" disagree. Nothing visible changes, because the next tick still drops the flag when no fresh note stands.

Every other claim I checked holds:
- **`slackcli/hook.go`:** lines 81 and 163 say "autonomy is on".
- **`severe.go`:** line 10 of the header says "when autonomy is on".
- **Ratchet:** the counts are 1725, 1393 and 1596, and `fileLengthRatchet` is in `package main`.
- **`loop.go`:** it is 992 lines.
  - The intake block's deferred triage record is at lines 889–893.
  - The `triageFailures` field and its comment are at lines 537–543, so the struct needs no new field.
- **`scankit`:** it parses through `parser.ParseFile` alone, with no type information.
- **`TestBeamModes_AFailedReadCostsItsOwnValue`:** it is tier1 (`tiergate.Require(t, 1)`).
- **Where the old subtests land:**
  - `PrimeDip` tests a level dip, which goes with full-since and full-left.
  - `OutageBelowFull` and `OutageAtFull` each restart across a gap from minute 1 to minute 30.
  - `UnreadLevelHoldsNothing` covers a note read once as unread (`LevelUnread`), which the card turns into `ChainUnread`.

Tool calls:
- One Bash call read `triage.go:178-230` (the `postTriage` owed-flag branch), `intake_test.go:280-380` (the subtest bodies) and `scankit`'s `File` and its parser use. My context had only grep fragments of these.

No throwaway repository created.
