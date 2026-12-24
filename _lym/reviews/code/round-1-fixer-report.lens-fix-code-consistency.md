```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set.

Sets left unchecked: none for F1, F3, F4, F8, F9, F11, F12 and F13. F2 was checked only for timed waits under `lymnet/`. F6 is a single entry. F7 has no set.

1. **LOW**: F13, the comment wording. `internal/gatecli/farmchoice_test.go:132` still reads "redialing says the farm is expected to dial again until the run has said that it waits."
   - The fix changed line 1 of the same file to "expected to connect", but left this member of the set, which the review did not name.
   - The field name `redialing` carries the same old idea.

2. **LOW**: F8, `State` in `lymnet/farmserve/units.go` now asks for `--property=LoadState,UnitFileState,ActiveState,NeedDaemonReload`.
   - The `show` recordings in `lymnet/testkit/farmkit/testdata/systemd.txt` (not-found, disabled, enabled-inactive, active) still record the three-property command and hold no `NeedDaemonReload` line.
   - `systemd.go` calls these "recordings of the real programs", and they are no longer recordings of the command the code runs.
   - No test drives the `NeedDaemonReload: yes` path. The tests still pass, because an absent line reads as no.

3. **LOW**: F1, the log lines in `lymnet/peerservice/farmconn.go` (lines 429 and 435, "a farm connection opened" and "ended").
   - They log `peer`, `origin` and `serves`, but not `key.hub`.
   - Two hubs of one origin now hold two connections whose log lines are identical, so a reader cannot tell which hub's connection ended.
   - The "farm listener takes no connection" debug line in `farmkeep.go` has the same gap.

Checked and consistent:
- Every `farmKey` and `PeerFarm` literal carries the hub.
- The `git grep` causes in the F4 trailers that I re-ran all find nothing outside `_lym`.
- No "handoff socket", `PeerForwardsDirName` or "forwarded peer port" text remains. The "stored pairings" comments that remain describe an earlier build's files and are correct.
- `lymnet/peerservice/doc.go:87` and `lymnet/farmserve/serve.go:141` already say one connection per hub.
- I found no doc stating the old request burst.

Tool calls (6):
- A repo-wide wording grep, which failed on a pathspec. My context had no search outside the review's named lines.
- The trailer greps, which failed the same way. My context had the trailer text but no verification of it.
- Timed waits under `lymnet/`, because my context showed only the listed entries, not the code's full set of waits.
- Text that keys farm connections by origin, because my context had no doc search for it.
- The re-run of the trailer and wording greps with a working exclude.
- Request-bound docs, `farmKey` and `PeerFarm` literals, and whether `sshlink.go` or `mail.go` changed on this branch, none of which my context showed.

I created no throwaway repositories.
