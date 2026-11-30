```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that this round's change set agrees with the decisions, criteria and cross-references it touches.

**MEDIUM: D8 bullet 2 (pidfd change) contradicts D8 bullet 4 and the D8 criterion**
- Changed text: "refuses the peer when the pidfd polls readable, which it does once the sender has exited, reaped or not".
- Summary: the new sentence refuses the peer outright, which reads as refusing every verb. The siblings refuse every verb except `deliver` and `confirm` to such a peer.
- Evidence: D8 bullet 4 says "Every daemon serves only the cross-hub verbs `deliver` and `confirm`, and refuses every other verb, to a peer … whose process is gone or unreadable." The D8 acceptance criterion this round extended (old line 701) says "refuses every verb but `deliver` and `confirm` from … a sender that exits before the daemon reads it, including a sender that exited unreaped". The old fdinfo check fed "whose process is gone"; the new wording no longer goes through that bullet.
- The fix should say the daemon treats the peer as gone, so bullet 4's rule applies, instead of saying it refuses the peer.

**LOW: D11 still calls the shared environment "the server environment"**
- Changed text: D3 now names it "the area's environment, which the launcher, the server and every session and watchdog `boot` starts hold".
- Summary: D11 was not updated to match. It is still true there, but a reader would notice the old name.
- Evidence: D11 says "the server environment the supervisor builds (D3), which every process inside inherits".

**LOW: D3 criterion (old line 663) now has a comma splice**
- Changed text: "a pane's environment holds none of them, no `/proc/&lt;pid&gt;/environ` a pane can read of a process of the area, … holds any of them, the pane's environment holds `TMPDIR`, …, and holds D11's … entries".
- Summary: three independent clauses are joined by commas, so it is hard to tell which clause the final "and holds D11's … entries" belongs to.
- Evidence: the criterion text quoted above.

No further tool calls made.
